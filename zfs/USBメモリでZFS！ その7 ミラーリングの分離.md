<!-- https://qiita.com/belgianbeer/items/bd852a4c1c3ab21a76bb -->
# USBメモリでZFS！ その7 ミラーリングの分離

ZFSのミラーリングでは、ミラーリングを構成するvdevを分離してそれぞれ独立したプールとして使えます。今回はそのミラーリングの分離の実験をやってみます。

## ミラーリングプールの作成

いつもはFreeBSDで実験していますが、、今回はLinuxのZFS環境で使います。まずは元になるミラーリングプールの作成です。これについては[その4 ミラーリングを試してみる](https://qiita.com/belgianbeer/items/d5e783856d2bbe7ba675)でも試しているので、そのまま同じことを実行します。

```shell
# zpool create -O atime=off -O compression=lz4 upool mirror usb0 usb1
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool       1.75G   133K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0  1.75G   133K  1.75G        -         -     1%  0.00%      -    ONLINE
    usb0    1.84G      -      -        -         -      -      -      -    ONLINE
    usb1    1.84G      -      -        -         -      -      -      -    ONLINE
# zfs list upool
NAME    USED  AVAIL  REFER  MOUNTPOINT
upool   112K  1.62G    24K  /upool
```

プールができたので、分離したときにわかりやすいようにファイルを一つ作っておきます。

```shell
# ls /upool
# touch /upool/split
# ls -l /upool
total 1
-rw-r--r-- 1 root root 0 Dec 31 16:48 split
```

## ミラーリングの分離

準備ができたので実際にミラーリングを分離してみます。今回は単純にupoolをvpoolに分け、分離には`zpool split`コマンドを使います。

```shell
# zpool split upool vpool
# zpool list -v upool
NAME        SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool      1.75G   130K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  usb0     1.84G   130K  1.75G        -         -     1%  0.00%      -    ONLINE```
```

この通りupoolはusb0だけからなるプールになりました。vpoolはどうなったかというと次の通り、サーバー上にはありません。

```shell
# zpool list -v vpool
cannot open 'vpool': no such pool
```

vpoolはサーバーに接続されただけの状態になっていますので、`zpool import`で確認できます。

```shell
# zpool import
  pool: vpool
    id: 18068168434093973534
 state: ONLINE
action: The pool can be imported using its name or numeric identifier.
config:

        vpool       ONLINE
          usb1      ONLINE
```

実際にimportしてみます。

```shell
# zpool import vpool
# zpool list -v vpool
NAME        SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
vpool      1.75G   178K  1.75G        -         -     4%     0%  1.00x    ONLINE  -
  usb1     1.84G   178K  1.75G        -         -     4%  0.00%      -    ONLINE
# zfs list vpool
NAME    USED  AVAIL  REFER  MOUNTPOINT
vpool   141K  1.62G    24K  /vpool
```

先ほど作ったファイルを確認します。

```shell
# ls -l /upool /vpool
/upool:
total 1
-rw-r--r-- 1 root root 0 Dec 31 16:48 split

/vpool:
total 1
-rw-r--r-- 1 root root 0 Dec 31 16:48 split
```

この通り両方のディレクトリには同じファイルが存在し、もともと同じものが分離された様子がわかります。

## vdevを指定してsplitを実行する

前述の`zpool split`ではvdevを指定してませんが、splitの実行時に`vdev`を指定し、指定デバイスの独立プールを作ることもできます。まず実験のために3重のミラーリングプールを作ります。

```shell
# zpool create -O atime=off -O compression=lz4 upool mirror usb0 usb1 usb2
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool       1.75G   114K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0  1.75G   114K  1.75G        -         -     1%  0.00%      -    ONLINE
    usb0    1.84G      -      -        -         -      -      -      -    ONLINE
    usb1    1.84G      -      -        -         -      -      -      -    ONLINE
    usb2    1.84G      -      -        -         -      -      -      -    ONLINE
# zfs list upool
NAME    USED  AVAIL  REFER  MOUNTPOINT
upool   114K  1.62G    24K  /upool
```

この状態からusb1を指定してsplitを実行してみます。

```shell
# zpool split upool vpool usb1
cannot open '/dev/disk/by-partlabel/usb1': Device or resource busy
```

実験した時点ではこのようなエラーメッセージが出るのですが、バグなのかよくわからないですが、実際には正しく動作していて次のようにupoolはusb0とusb2のミラーリングになっているのが確認できます。

```shell
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool       1.75G   148K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0  1.75G   148K  1.75G        -         -     1%  0.00%      -    ONLINE
    usb0    1.84G      -      -        -         -      -      -      -    ONLINE
    usb2    1.84G      -      -        -         -      -      -      -    ONLINE
```

`zpool import`を実行するとusb1から成るvpoolを確認できます。

```shell
# zpool import
  pool: vpool
    id: 11358431355103756938
 state: ONLINE
action: The pool can be imported using its name or numeric identifier.
config:

        vpool       ONLINE
          usb1      ONLINE
```

## おわりに

「USBメモリでZFS！」はこれで7回目となります。複数個のUSBメモリとUSBハブを用意すればZFSプールの様々な実験ができることがお分かりいただけたと思います。本シリーズはこれで一旦終了としますが、筆者の手元にはこの実験環境がそのまま残るので必要に応じてまたなにか実験を行ってみるかもしれません。ZFSにはこれまでに触れなかったプール構成として[dRAID](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/dRAID%20Howto.html)もありますので興味のある方は実験してみるのも良いと思います。


## シリーズ「USBメモリでZFS！」

- [USBメモリでZFS！](https://qiita.com/belgianbeer/items/156251d0675d456c2207)
- [USBメモリでZFS！ その2 RAIDZを壊して修復してみる](https://qiita.com/belgianbeer/items/9726a3e8be624c4cedf2)
- [USBメモリでZFS！ その3 RAIDZ2を試してみる](https://qiita.com/belgianbeer/items/035227ac9cc3e59747da)
- [USBメモリでZFS！ その4 ミラーリングを試してみる](https://qiita.com/belgianbeer/items/d5e783856d2bbe7ba675)
- [USBメモリでZFS！ その5 ストライピングを試してみる](https://qiita.com/belgianbeer/items/b5657c8cfd69d4f3c298)
- [USBメモリでZFS！ その6 ストライピングとの合わせ技](https://qiita.com/belgianbeer/items/a203f893b0c7c71be7e5)
- [USBメモリでZFS！ その7 ミラーリングの分離](https://qiita.com/belgianbeer/items/bd852a4c1c3ab21a76bb)

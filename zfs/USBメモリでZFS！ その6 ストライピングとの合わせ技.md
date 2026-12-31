<!-- https://qiita.com/belgianbeer/items/a203f893b0c7c71be7e5 -->
# USBメモリでZFS！ その6 ストライピングとの合わせ技

## はじめに

[本シリーズ その5](https://qiita.com/belgianbeer/items/b5657c8cfd69d4f3c298)でストライピングを試しました。ストライピングはvdevを結合した構成ですから、単体のデバイスだけでなくミラーリング等のvdevを組み合わせることができます。今回はストラインピングをベースにいくつかのvdevの組み合わせを紹介します。

## ミラーリングとストライピングの組み合わせ

ストライピングと最もよく組み合わせられるのがミラーリングです。冗長性の無いストライピングの欠点をミラーリングでカバーする形になります。次の例は2台ずつのミラーを2組作り、それをストライピングする構成です。プール作成時には、`mirror`を必要なところに並べる形で指定します。

```sh
# zpool create -O atime=off -O compression=lz4 upool mirror gpt/usb0 gpt/usb1 mirror gpt/usb2 gpt/usb3
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         3.50G   508K  3.50G        -         -     2%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   301K  1.75G        -         -     2%  0.01%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
  mirror-1    1.75G   208K  1.75G        -         -     2%  0.01%      -    ONLINE        -
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb3  1.84G      -      -        -         -      -      -      -    ONLINE        -
```

ミラーリングとストライピングの組み合わせはRAID 10（「じゅう」とか「テン」ではなく「イチゼロ」、RAID 1+0とも表記）に相当します。またストライピングとミラーリングの組み合わせは、当初ミラーで運用していて、後からミラーを追加する形でも構成できます。

ミラーリング構成時

```sh
# zpool create -O atime=off -O compression=lz4 upool mirror gpt/usb0 gpt/usb1
```

ミラーリングを追加して容量増加

```sh
# zpool add upool mirror gpt/usb2 gpt/usb3
```

これで前述の、同時に作る構成と同じものになります。RAIDO 10のミラーリングとストライピングの組み合わせは管理しやすく相性が良いため、比較的多く利用される構成と言えます。

## ストライピングとRAIDZの組み合わせ

ストライピングと組み合わせられるのはミラーだけでなく、RAIDZやRAIDZ2なども組み合わせられます。そんなに多数のデバイスは用意できないので例だけにとどめますが、6台のストレージを用意して2組のRAIDZを組み合わせるのであれば次のように操作します[^raidz]。

```sh
# zpool create -O atime=off -O compression=lz4 pool raidz vdev0 vdev1 vdev2 raidz vdev3 vdev4 vdev5
```

[^raidz]:ストレージが6台あるなら耐障害性を考慮するとRAIDZ2を使うほうが一般的です。

## 変則的なストライピング

これだけで話が終わると記事としては少々寂しいので(笑)、USBメモリでを使う実験としては変則的なストライピングをいくつか試してみます。

### 1台 + RAIDZのストラインピング

初めは1台で構成するプールにRAIDZを追加してみます。まず単純なプールを作ります。

```sh
# zpool create -O atime=off -O compression=lz4 upool gpt/usb0
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool       1.75G   123K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  gpt/usb0  1.84G   123K  1.75G        -         -     1%  0.00%      -    ONLINE        -
```

残りの3個のUSBメモリをRAIDZで構成してupoolに追加してみます。

```sh
# zpool add upool raidz gpt/usb1 gpt/usb2 gpt/usb3
invalid vdev specification
use '-f' to override the following errors:
mismatched replication level: pool uses disk and new vdev is raidz
```

`mismatched replication level`でエラーになりました。普通に運用するのであればこんないびつな構成は作らない～んですね。エラーメッセージにもあるように`-f`を指定すれば強制的に実行できます。

```sh
# zpool add -f upool raidz gpt/usb1 gpt/usb2 gpt/usb3
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         7.25G   188K  7.25G        -         -     0%     0%  1.00x    ONLINE  -
  gpt/usb0    1.84G   188K  1.75G        -         -     1%  0.01%      -    ONLINE        -
  raidz1-1    5.50G      0  5.50G        -         -     0%  0.00%      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb3  1.84G      -      -        -         -      -      -      -    ONLINE        -
```

この通り`usb0`のシングルデバイスと`raidz-1`が並ぶ、見た目にもアンバランスな組み合わせのストライピングとなりました。

### RAIDZ + 1台のストラインピング

今度は逆にRAIDZに対してシングルデバイスを追加してみます。

```sh
# zpool create -O atime=off -O compression=lz4 -f upool raidz gpt/usb0 gpt/usb1 gpt/usb2
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         5.50G   277K  5.50G        -         -     0%     0%  1.00x    ONLINE  -
  raidz1-0    5.50G   277K  5.50G        -         -     0%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE        -
# zpool add upool gpt/usb3
invalid vdev specification
use '-f' to override the following errors:
mismatched replication level: pool uses raidz and new vdev is disk
```

やっぱり同様にエラーになるので `-f`を指定して強制します。

```sh
# zpool add -f upool gpt/usb3
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         7.25G   335K  7.25G        -         -     0%     0%  1.00x    ONLINE  -
  raidz1-0    5.50G   308K  5.50G        -         -     0%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE        -
  gpt/usb3    1.84G    27K  1.75G        -         -     0%  0.00%      -    ONLINE        -
#
```

先の例とは逆のいびつな構成ができました。

### ミラーリングに1台づつの順次追加

次はミラーリングに対しえシングルデバイスを追加してみます。

```sh
# zpool create -O atime=off -O compression=lz4 upool mirror gpt/usb0 gpt/usb1
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         1.75G   123K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   123K  1.75G        -         -     1%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
# zpool add upool gpt/usb2
invalid vdev specification
use '-f' to override the following errors:
mismatched replication level: pool uses mirror and new vdev is disk
```

`mismatched replication level`のエラーがミラーに対してのものに変わっています。やはり`-f`で強制実行します。

```sh
# zpool add -f upool gpt/usb2
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         3.50G   166K  3.50G        -         -     0%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   140K  1.75G        -         -     1%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
  gpt/usb2    1.84G    27K  1.75G        -         -     0%  0.00%      -    ONLINE        -
```

このとおり、mirror-0とusb2が並ぶいびつな構成になりました。

シングルデバイスに対しては`zpool attach`を使ってさらにデバイスを追加することで、ミラーリングに変更できます。この場合は`usb2`に対して`usb3`をattachします。

```sh
# zpool attach upool gpt/usb2 gpt/usb3
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         3.50G   242K  3.50G        -         -     0%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   114K  1.75G        -         -     1%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
  mirror-1    1.75G   128K  1.75G        -         -     0%  0.00%      -    ONLINE        -
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb3  1.84G      -      -        -         -      -      -      -    ONLINE        -
```

最初に説明したミラーリングを組み合わせたストラインピングの構成になりました。

これらのいびつなストライピングの組み合わせは、あくまでも実験での例となります。筆者も今回初めて試しました。

## シリーズ「USBメモリでZFS！」

- [USBメモリでZFS！](https://qiita.com/belgianbeer/items/156251d0675d456c2207)
- [USBメモリでZFS！ その2 RAIDZを壊して修復してみる](https://qiita.com/belgianbeer/items/9726a3e8be624c4cedf2)
- [USBメモリでZFS！ その3 RAIDZ2を試してみる](https://qiita.com/belgianbeer/items/035227ac9cc3e59747da)
- [USBメモリでZFS！ その4 ミラーリングを試してみる](https://qiita.com/belgianbeer/items/d5e783856d2bbe7ba675)
- [USBメモリでZFS！ その5 ストライピングを試してみる](https://qiita.com/belgianbeer/items/b5657c8cfd69d4f3c298)
- [USBメモリでZFS！ その6 ストライピングとの合わせ技](https://qiita.com/belgianbeer/items/a203f893b0c7c71be7e5)
- [USBメモリでZFS！ その7 ミラーリングの分離](https://qiita.com/belgianbeer/items/bd852a4c1c3ab21a76bb)

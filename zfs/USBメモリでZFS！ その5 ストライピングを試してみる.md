<!-- https://qiita.com/belgianbeer/items/b5657c8cfd69d4f3c298 -->
# USBメモリでZFS！ その5 ストライピングを試してみる

## はじめに

USBメモリでZFS！のシリーズも5回目となります。今回は今までとは違い **冗長性の無い構成** である、RAID 0、ストライピングを試してみます。

今回の題目であるストライピングのストライプ(stripe)とは縞を表す言葉です。つまり1台のストレージを小さいブロックに区切って扱うことから、図にすると縞模様となるわけでストライピングと呼ばれます。RAIDZやRAIDZ2、そしてミラーについてもストレージを細かいブロックに分けて管理するので、その意味ではストライピングと言えますが、多くの場合単にストライピングはRAID 0の構成を指します。

## vdevとは

ここまでの記事では`vdev`という言葉を使ってきませんでしたが、ストライピングの話の前にZFSの`vdev`について説明します。

`vdev`はvirtual device（仮想デバイス）のことで、`man zpool-create`を見ると、次のように記述されています。

```text
NAME
     zpool-create – create ZFS storage pool

SYNOPSIS
     zpool create [-dfn] [-m mountpoint] [-o property=value]…
           [-o feature@feature=value]
           [-o compatibility=off|legacy|file[,file]…]
           [-O file-system-property=value]… [-R root] [-t tname] pool vdev…
```

プール名のあとに指定するものは`vdev`とあり、プールは`vdev`を組み合わせていることがわかります。つまり`vdev`はプールを構成するデバイスです。`vdev`には次のようなものがあります。

- ストレージデバイス1台だけ
- 複数のデバイスを組み合わせたmirror
- 複数のデバイスを組み合わせたraidz / raidz2
- 他(本シリーズでは未利用のもの)

`zpool list -v` で表示される `mirror-0` や `raidz2-0` がvdevで、そこにぶら下がっているデバイスがvdevを構成する物理デバイスです。ストレージデバイスが1台だけの場合、`mirror-0` 等の仮想敵な名前は無く物理デバイスがそのまま`vdev`となります。

そしてプールは`vdev`階層構造の頂点ということになります。次の例を見てください。

```shell
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool            7G   630M  6.38G        -         -     0%     8%  1.00x    ONLINE  -
  raidz1-0       7G   630M  6.38G        -         -     0%  8.79%      -    ONLINE
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE
    gpt/usb3  1.84G      -      -        -         -      -      -      -    ONLINE
```

RAIDZを構成した例ですが、ここで`upool`は`vdev`である`raidz1-0`で構成されていて、`raidz1-01`は`gpt/usb0` から`gpt/usb3`までの4つのデバイスから構成されていることになります。

ZFSはプールへの読み書きを、下のレベルの`vdev`に対して分散して行います。`vdev`が複数あれば、その間では常になんらかのストライピングが行われています。mirror vdevの中では同じデータが複数デバイスに書かれ、raidz vdevの中ではパリティで冗長性が確保されます。

この先は、この「プール＝vdevの集まり」「vdevの間はストライピング」という見方で説明します。

## RAID 0: ストライピングとは

すでに書いたように、ストライピングはRAID 0で、複数のストレージデバイスにデータを分散して書き込みます。ミラーリングやRAIDZと違い、同じデータを2重に持つわけでもパリティを持つわけでもないので、冗長性はありません。代わりに、容量は組み合わせたデバイスの合計になり、読み書きも複数のデバイスに分散されます。

ZFSでは `mirror` や `raidz` といったキーワードを付けずにデバイスを並べると、それぞれが単独のトップレベルvdevとなり、プール全体がストライピング構成になります。初期化したUSBメモリ[^init]を用意します。

[^init]:USBメモリの初期化については、本シリーズ初回の「[USBメモリでZFS！](https://qiita.com/belgianbeer/items/156251d0675d456c2207)」の記事を参照してください。もし以前にテストで作ったプールが残っているのであれば、一旦`zpool destroy`で破棄します。

次は、FreeBSDでストライピングのプールを作る例です。

```sh
# zpool create -O atime=off -O compression=lz4 upool gpt/usb0 gpt/usb1 gpt/usb2 gpt/usb3
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool          7G   130K  7.00G        -         -     0%     0%  1.00x    ONLINE  -
  gpt/usb0  1.84G  47.5K  1.75G        -         -     0%  0.00%      -    ONLINE        -
  gpt/usb1  1.84G  35.5K  1.75G        -         -     0%  0.00%      -    ONLINE        -
  gpt/usb2  1.84G      0  1.75G        -         -     0%  0.00%      -    ONLINE        -
  gpt/usb3  1.84G  47.5K  1.75G        -         -     0%  0.00%      -    ONLINE        -
```

Linuxの場合は次のようにデバイス名を指定することになります。

```sh
# zpool create -O atime=off -O compression=lz4 upool disk/by-partlabel/usb0 \
                     disk/by-partlabel/usb1 disk/by-partlabel/usb2 disk/by-partlabel/usb3
# zpool list -v upool
NAME        SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         7G   124K  7.00G        -         -     0%     0%  1.00x    ONLINE  -
  usb0     1.84G  45.5K  1.75G        -         -     0%  0.00%      -    ONLINE
  usb1     1.84G  33.5K  1.75G        -         -     0%  0.00%      -    ONLINE
  usb2     1.84G      0  1.75G        -         -     0%  0.00%      -    ONLINE
  usb3     1.84G  45.5K  1.75G        -         -     0%  0.00%      -    ONLINE
```

`zpool list -v` では、ミラーリングのときの `mirror-0` やRAIDZ2のときの `raidz2-0` のような中間のvdevが無く、usb0〜usb3の4台が `upool` の直下に並ぶはずです。容量は4台分の合計になるので、これまでの構成と比べると次のようになります。

- RAIDZ：5.07GB
- RAIDZ2：3.36GB
- ミラーリング：1.75GB
- ストライピング： 7GB

読み書きの分散という意味では、複数のデバイスに同時にアクセスできる構成ほど効果があります。とはいえあまりに台数が多い構成は現実的ではなく、実用的には10台程度までにとどめるべきでしょう。また今回のようにUSBメモリを使う場合は、[ミラーリングの記事](https://qiita.com/belgianbeer/items/d5e783856d2bbe7ba675)の脚注に書いたように同時書き込みはできません。

ストライピングには冗長性がありません。ストライピングを構成しているストレージの1台でも壊れればプール全体が使えなくなります。ミラーリングやRAIDZ／RAIDZ2のように壊れたら修復することはできず、壊れた時点でデータは失われます。容量と速度のための構成であって、大切なデータを置く構成ではない、というのがストライピングの位置づけです。

ミラーリングやRAIDZ等では組み合わせるストレージデバイスの容量がそろっていない場合は一番小さいデバイスに合わせられますが、ストライピングでは容量違いのものであっても組み合わせることができます。

## 後からvdevを追加して容量を増やす

ストライピングのプールは、最初から手元のストレージを全部使って作る必要はありません。プールはvdevの集まりなので、後からvdevを追加すれば、その分だけ容量を増やせます。

例えば最初はUSBメモリ2個でプールを作ります。この時点では、デバイス1台だけのvdevが2つある構成です。

```sh
# zpool destroy upool
# zpool create -O atime=off -O compression=lz4 upool gpt/usb0 gpt/usb1
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool       3.50G   126K  3.50G        -         -     0%     0%  1.00x    ONLINE  -
  gpt/usb0  1.84G    46K  1.75G        -         -     0%  0.00%      -    ONLINE        -
  gpt/usb1  1.84G    80K  1.75G        -         -     0%  0.00%      -    ONLINE        -
```

容量が足りなくなったら、残りのUSBメモリを新しいvdevとして `zpool add` で追加します。

```sh
# zpool add upool gpt/usb2 gpt/usb3
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool          7G   195K  7.00G        -         -     0%     0%  1.00x    ONLINE  -
  gpt/usb0  1.84G  80.5K  1.75G        -         -     0%  0.00%      -    ONLINE        -
  gpt/usb1  1.84G   114K  1.75G        -         -     0%  0.00%      -    ONLINE        -
  gpt/usb2  1.84G      0  1.75G        -         -     0%  0.00%      -    ONLINE        -
  gpt/usb3  1.84G      0  1.75G        -         -     0%  0.00%      -    ONLINE        -
  ```

usb2とusb3は、それぞれデバイス1台だけのvdevとしてプールに追加されます。プールの容量は追加した分だけ増え、最終的には初めから4台で作った場合と同じ4台分の容量になります。実運用ではZFSで運用しているサーバーでストレージが不足した場合に、別のストレージを追加して容量を増やすことも行われます。

ただし後から追加する場合には気を付けないといけない点があります。

1つ目は、vdevが追加されたからといって、すでにあるデータが新しいvdevへ自動的に引っ越すわけではないことです。既存のデータは元のvdevに残ったままで、追加後の書き込みが発生することでデータが新しいvdevを含めて分散されます。そのため追加直後はvdevごとの使用量に偏りがありますが、使い続けて新しい書き込みがあることで平均化されていきます。

2つ目は、冗長性が無いことに変わりはないことです。追加したvdevもデバイス1台だけの構成なので、元のvdevと同様に、そのデバイスが壊れればプール全体が使えなくなります。vdevを追加するということは、容量が増えると同時に壊れると困るデバイスも増えるということです。冗長性を持たせたまま容量を増やしたい場合は、単体のデバイスではなく例えばmirror vdevの形で追加します。これについては[次回](https://qiita.com/belgianbeer/items/a203f893b0c7c71be7e5)に説明します。

なおストライピングのvdevは取り除くこともできます。`zpool remove` でトップレベルvdevを指定すると、そのvdevにあったデータは残りのvdevへ退避（evacuation）され、退避が終わればそのvdevをプールから外せます。もちろん取り外すデバイスに記録されている分の容量が、他のデバイスの空き容量の合計より少ない場合でないとできません。FreeBSDでは13.0-RELEASE以降で使える機能で、実際にプールを縮小する手順は「[ZFSプールを縮小する](https://qiita.com/belgianbeer/items/7483f17548ad217f18a0)」に書いた通りです。

<!-- ただし取り除けるのは単体デバイスのvdevやmirror vdevで、raidz／raidz2のvdevは取り除けません。また残りのvdevにデータを退避できるだけの空き容量が必要で、退避には使用量に応じた時間がかかります。取り除いた後には `indirect-0` という痕跡のエントリが残り、これを消すことはできません。そのため後戻りできるとはいえ、追加するvdevの構成（単体か、mirrorか）はあらかじめ決めてから実行する方がよいことに変わりはありません。-->

## シリーズ「USBメモリでZFS！」

- [USBメモリでZFS！](https://qiita.com/belgianbeer/items/156251d0675d456c2207)
- [USBメモリでZFS！ その2 RAIDZを壊して修復してみる](https://qiita.com/belgianbeer/items/9726a3e8be624c4cedf2)
- [USBメモリでZFS！ その3 RAIDZ2を試してみる](https://qiita.com/belgianbeer/items/035227ac9cc3e59747da)
- [USBメモリでZFS！ その4 ミラーリングを試してみる](https://qiita.com/belgianbeer/items/d5e783856d2bbe7ba675)
- [USBメモリでZFS！ その5 ストライピングを試してみる](https://qiita.com/belgianbeer/items/b5657c8cfd69d4f3c298)
- [USBメモリでZFS！ その6 ストライピングとの合わせ技](https://qiita.com/belgianbeer/items/a203f893b0c7c71be7e5)
- 続く

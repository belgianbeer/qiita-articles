<!-- https://qiita.com/belgianbeer/items/d5e783856d2bbe7ba675 -->
# USBメモリでZFS！ その4 ミラーリングを試してみる

## はじめに

USBメモリでZFS！のシリーズも今回で4回目となります。今までは冗長性のあるRAID 5であるRAIDZ、RAID 6のRAIDZ2での構成を試しましたが、今回はRAID 1のミラーリングを試してみます。

## RAID 1: ミラーリングとは

ミラーリングはRAIDの分類ではRAID 1で、2台以上の同一サイズのストレージデバイスを組み合わせ、それぞれに同じデータを書き込みます。同じデータが書き込まれているので、いずれか1台が正常であればデータの可用性が保証されます。違うサイズのストレージを組み合わせることもできますが、ミラーリングの容量としては小さい方のストレージで制限されます。

実際にミラーを作成してみます。初期化したUSBメモリ[^init]を2個組み合わせて、FreeBSDであれば次のように操作します。これでupoolというミラーリングのZFSプールができます。

[^init]:USBメモリの初期化については、本シリーズ初回の「[USBメモリでZFS！](https://qiita.com/belgianbeer/items/156251d0675d456c2207)」の記事を参照してください。もし以前にテストで作ったプールが残っているのであれば、一旦`zpool destroy`で破棄します。

```sh
# zpool create -O atime=off -O compression=lz4 upool mirror gpt/usb0 gpt/usb1
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         1.75G   141K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   141K  1.75G        -         -     1%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
```

Linuxの場合はデバイス名が変わり、GPTのパーティションのラベル名だけでよいので次のようになります。

```sh
# zpool create -O atime=off -O compression=lz4 upool mirror usb0 usb1
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool       1.75G   144K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0  1.75G   144K  1.75G        -         -     1%  0.00%      -    ONLINE
    usb0    1.84G      -      -        -         -      -      -      -    ONLINE
    usb1    1.84G      -      -        -         -      -      -      -    ONLINE
```

ミラーリングではプールの容量は元のUSBメモリのサイズのままになりますから、この通り1.75GBとなります。

RAIDZやRAIDZ2ではプールを作成時点で必要な数のストレージを用意しないと構成できないですが、ミラーリングであれば単純なシングル構成で運用を始めたZFSプールに、後からストレージを追加して構成できます。次はその作成例で、すでに1台で構成したプールがある場合を例にしてみます。

```sh
# zpool list -v upool
NAME         SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool       1.75G   123K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  gpt/usb0  1.84G   123K  1.75G        -         -     1%  0.00%      -    ONLINE        
```

upoolにusb1を追加してミラーを作ります。追加には`zpool attach`を使います。

```sh
# zpool attach upool gpt/usb0 gpt/usb1
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         1.75G   212K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   212K  1.75G        -         -     1%  0.01%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
#
```

この通り upool は、最初に作ったミラーと同じ構成になりました。

## トリプルミラーリング

多くの場合ミラーリングは2台で構成しますが、耐障害性を向上する目的で3台以上を組み合わせることもあり、トリプルミラーリングとか三重ミラー等と呼ばれます。実際筆者がオフィスで利用しているサーバーは6TBのストレージを3台組み合わせた三重ミラーで運用しています。3台で構成されていれば2台の余裕があるわけで、1台に障害が発生したときのリカバリー時にさらにもう1台に障害が発生してもストレージとしての可用性が保証できます。

作り方は簡単で、次のようにストレージを3台組み合わせるだけです。もしプールが残っているなら、一旦`zpool destroy upool`でプールを廃棄してから試します。

```sh
# zpool create -O atime=off -O compression=lz4 upool mirror gpt/usb0 gpt/usb1 gpt/usb2
```

ZFSではすでに構成済のミラーリングに対して3台目のストレージを追加する方法もあります。

```sh
# zpool list -v upool　　　　　　　# ミラーリングの確認。usb0とusb1の2台で構成
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         1.75G   141K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   141K  1.75G        -         -     1%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
# zpool attach upool gpt/usb0 gpt/usb2    # zpool attachでストレージを追加
# zpool list -v upool　　　　　　　# usb2 が加わり、トリプルミラーになっていることを確認
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         1.75G   146K  1.75G        -         -     1%     0%  1.00x    ONLINE  -
  mirror-0    1.75G   146K  1.75G        -         -     1%  0.00%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb1  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE        -
```

3台構成のミラーリングから2台構成のミラーリングへの変更も`zpool detach`で行えます。前述の3台構成からusb1を外してみます。

```sh
# zpool detach upool gpt/usb1
# zpool list -v upool
NAME           SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
upool         1.75G  1.08M  1.75G        -         -     5%     0%  1.00x    ONLINE  -
  mirror-0    1.75G  1.08M  1.75G        -         -     5%  0.06%      -    ONLINE        -
    gpt/usb0  1.84G      -      -        -         -      -      -      -    ONLINE        -
    gpt/usb2  1.84G      -      -        -         -      -      -      -    ONLINE        -
```

この通り、通常のミラーリングに切り替わりました。

さらにusb0またはusb2のどちらかを`zpool detach`すれば、残ったほうで1台の単純なプールとなります。もちろん1台になることで冗長性もなくなります。

## ミラーリングの特徴

ミラーリングのパフォーマンス面の特徴としては、複数のストレージに同じデータを書き込むため書き込み時間が台数に応じて増えそうに思えますが、多くの場合は複数のストレージに対して同時書き込みが可能であるため[^usb]、実際には書き込み時間の増加はほとんどありません。つまり通常のシングル構成のストレージとほぼ同等となります。そして**読み出しでは、各ストレージからの読み出しが交互に行われるため負荷の低減と(特にHDDでは)ランダムアクセス性能が向上** します。

[^usb]:今回の実験に使っているUSBメモリの場合は同時書き込みはできないので、書き込み時間は伸びます。SATA接続のHDD/SSDやNVMeのストレージであれば同時書き込みできます。

容量面では常にストレージ1台分で複数組み合わせても増加することは無いため、ミラーリングでは50%、トリプルミラーリングでは33%にまで効率が低下します。

ミラーリングでの障害発生時の対応についてはRAIDZやRAIDZ2の場合と同様なので今回は省略します。

またミラーリングであれば、大きなストレージへの交換による容量増設もミラーの replace で行えます。実例は「[ZFSミラープールのディスク交換による容量増設](https://qiita.com/belgianbeer/items/8df197588462cd7f6b45)」で2TB×2から6TB×2への交換を書いているので、そちらを参照してください。

## シリーズ「USBメモリでZFS！」

- [USBメモリでZFS！](https://qiita.com/belgianbeer/items/156251d0675d456c2207)
- [USBメモリでZFS！ その2 RAIDZを壊して修復してみる](https://qiita.com/belgianbeer/items/9726a3e8be624c4cedf2)
- [USBメモリでZFS！ その3 RAIDZ2を試してみる](https://qiita.com/belgianbeer/items/035227ac9cc3e59747da)
- [USBメモリでZFS！ その4 ミラーリングを試してみる](https://qiita.com/belgianbeer/items/d5e783856d2bbe7ba675)
- [USBメモリでZFS！ その5 ストライピングを試してみる](https://qiita.com/belgianbeer/items/b5657c8cfd69d4f3c298)
- [USBメモリでZFS！ その6 ストライピングとの合わせ技](https://qiita.com/belgianbeer/items/a203f893b0c7c71be7e5)
- [USBメモリでZFS！ その7 ミラーリングの分離](https://qiita.com/belgianbeer/items/bd852a4c1c3ab21a76bb)

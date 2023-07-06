# Vue.js
+ ビュー(見た目)の生成に特化したフレームワーク

## URL
+ https://ja.vuejs.org

## CDN経由での利用
```
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
```

## メリット
+ シンプルでわかりやすい
+ 多言語だとModel(データ管理)やControl(制御)をフレームワークが管理しているが, Vue.jsではView(見た目)だけを管理.

## デメリット
+


## HTMLを作成する
```
<div id="img_unit">
  <div class="photo" v-for="Photo in Photos">
    <img :src="Photo.path">
    <div class="inner"><p>{{Photo.caption}}<span>{{Photo.name}}</span></p>
  </div>
</div>
```
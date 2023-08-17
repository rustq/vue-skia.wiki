## 大致流向

* v-group 把偏移等信息写入了 context
  * [soft-skia/src/provider.rs#L75-L106](https://github.com/rustq/vue-skia/blob/0.0.4/soft-skia/src/provider.rs#L75-L106)

* 在递归光栅化的时候把 context 透传进了各个子 shape 的 draw 方法第二个参数上
  * [soft-skia-wasm/src/lib.rs#L169](https://github.com/rustq/vue-skia/blob/0.0.4/soft-skia-wasm/src/lib.rs#L169)

* 并且每个 shape 都实现了对这个 context 带来污染的额外读写
  * [soft-skia/src/shape.rs#L211](https://github.com/rustq/vue-skia/blob/0.0.4/soft-skia/src/shape.rs#L211)

* invert clip 是直接用的 tiny_skia 的 Mask invert
  * [soft-skia/src/provider.rs#L126-L128](https://github.com/rustq/vue-skia/blob/0.0.4/soft-skia/src/provider.rs#L126-L128)

The preferred way for adding `DYFStore` to your project is using [CocoaPods](https://cocoapods.org):

``` 
pod 'DYFStore'
```

`OR`

```
pod 'DYFStore', '~> 2.1.0'
```

This will add the `DYFStore` core to your project. `DYFStore` also provides reference implementations for [Receipt verification](https://github.com/chenxing640/DYFStore/wiki/Receipt-verification) and [Transaction persistence](https://github.com/chenxing640/DYFStore/wiki/Transaction-persistence).

If you don't want or can't use `CocoaPods`, you can simply copy the files you need from the [DYFStore](https://github.com/chenxing640/DYFStore/tree/master/Classes) directory. The `DYFStore` core is a singleton class.

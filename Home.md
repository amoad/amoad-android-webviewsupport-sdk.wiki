<img src="https://www.amoad.com/images/logo.png">

# AMoAd WebViewSupport SDK for Android

## 対応バージョン
Android 4.0 ( API Level 14 ) 以降

## 導入方法

1. File > New > New Module から Import .JAR/.AAR Package を選択します。

![](Images/NewModule.png)

2. AMoAdWebViewSupport.aar を選択してください。

![](Images/ImportModule.png)

3. build.gradle の dependencies に AMoAdWebViewSupport プロジェクトを追加します。

```gradle
dependencies {
    implementation project(':AMoAdWebViewSupport')
}
```

## アプリ側の実装手順

1. WebView を引数に指定して AMoAdWebViewSupport インスタンスを生成します。

```kotlin
import com.amoad.webviewsupport.AMoAdWebViewSupport

class MainFragment : Fragment() {

    private lateinit var webView: WebView
    private lateinit var support: AMoAdWebViewSupport

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        val v = inflater.inflate(R.layout.fragment_main, root, attachToRoot)

        this.webView = v.findViewById(R.id.webview)
        this.support = AMoAdWebViewSupport(this.webView)

        return v
    }
}
```

2. onActivityCreated をオーバーライドし、 AMoAdWebViewSupport に activity インスタンスを設定してください。

```kotlin
    override fun onActivityCreated(savedInstanceState: Bundle?) {
        super.onActivityCreated(savedInstanceState)
        this.support.activity = activity
    }
```


3. [実装例](https://esa-pages.io/p/sharing/5063/posts/1109/2aaa08de64ac291fb19d.html)を参考に、広告 ID を WebView に渡すための実装を行ってください。


4. AMoAdWebViewSupport インスタンスに指定した WebView で広告を表示します。

```kotlin
    this.webView.loadUrl("https://example.com/ad.html")
```

## Web ページ側の実装手順

1. 管理画面から InView 検知タグを取得します。

![](Images/InViewTag.png)

2. Web ページの \<head> 内に InView 検知タグを設置します。

```html
<head>
    <!-- InView 検知タグ ( data-sid 属性にアドタグの sid を指定します ) -->
    <script src="https://j.amoad.com/js/viewability.js" type="text/javascript" charset="utf-8" data-sid="62056d310111552c000000..."></script>
</head>
```

3. [実装例](https://esa-pages.io/p/sharing/5063/posts/1109/2aaa08de64ac291fb19d.html)を参考に、アプリから広告 ID を受け取るための実装を行ってください。

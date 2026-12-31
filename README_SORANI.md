# شاخ و شار — پڕۆژەی iOS

ئەم پڕۆژەیە وەشانی HTML یاریی شاخ و شار لە Capacitor ـدا دەخاتە ناو ئەپی iOS ـی WKWebView. ناوی ئەپ: شاخ و شار. Bundle ID: `com.shaxwashar.game`.

## بۆ دروستکردنی IPA لە Codemagic (بەبێ Mac)
1. ئەم ZIP ـە لە GitHub repository ـێکی تایبەتی (Private) باربکە.
2. لە Codemagic هەژمار دروست بکە و repository ـەکە پەیوەست بکە.
3. Codemagic فایلەکەی `codemagic.yaml` دەخوێنێتەوە و workflow ـی `ios-test-build` هەڵبژێرە.
4. بۆ IPA ـی دامەزرێنراو لەسەر iPhone، پێویستە Apple Developer signing certificate و provisioning profile/Developer Portal integration لە Codemagic ڕێکبخرێت. ئەمە بە زانیاریی خۆت دەبێت؛ هیچ certificate یان password لەم پڕۆژەیەدا نییە.
5. پاش build، ئەگەر signing دروست بێت، فایلەکە لە Artifacts وەردەگریت.

## بۆچی لێرەوە IPA ی ئامادە نەدرا؟
IPA ی iOS دەبێت لە macOS/Xcode کۆمپایل بکرێت و بۆ دامەزراندن لەسەر iPhone بە certificate و provisioning profile ـی گونجاو واژۆ بکرێت. ئەم ژینگەیە Xcode/macOS یان Apple signing credentials ـی تێدا نییە؛ بۆیە دروستکردنی IPA ی واژۆکراو لێرە ناکرێت.

## ناوەڕۆک
- `www/index.html`: یاریی HTML ـی کاراکراو، لەگەڵ پاشەکەوتی localStorage.
- `capacitor.config.json`: ڕێکخستنی ئەپی iOS.
- `codemagic.yaml`: بناغەی cloud build ـی iOS.

تێبینی: ئەمە بناغەی تاقیکردنەوەی ئەپە؛ پێش بڵاوکردنەوە پێویستی بە تاقیکردنەوەی ڕاستەقینە لەسەر ئامێر و باشترکردنی gameplay هەیە.

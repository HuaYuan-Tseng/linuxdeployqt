# linuxdeployqt [![Build Status](https://github.com/probonopd/linuxdeployqt/actions/workflows/build.yaml/badge.svg?branch=master)](https://github.com/probonopd/linuxdeployqt/actions) ![Downloads](https://img.shields.io/github/downloads/probonopd/linuxdeployqt/total.svg) [![discourse](https://img.shields.io/badge/forum-discourse-orange.svg)](http://discourse.appimage.org/t/linuxdeployqt-new-linux-deployment-tool-for-qt/57) [![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/probonopd/AppImageKit?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) [![irc](https://img.shields.io/badge/IRC-%23AppImage%20on%20freenode-blue.svg)](https://webchat.freenode.net/?channels=AppImage)

**請注意：** 自 2024 年起，我已不再積極維護這個程式碼庫，改以 https://github.com/probonopd/go-appimage 為主。

這個 Linux 部署工具 `linuxdeployqt` 會以應用程式作為輸入，將該應用程式使用到的資源（例如函式庫、圖形資源與外掛）複製到同一個 bundle 中，讓它成為自包含的部署成果。產生出的 bundle 可以作為 AppDir 或 [AppImage](https://appimage.org/) 發佈給使用者，也可以放入跨發行版的套件中。它可作為建置流程的一部分，用來部署以 C、C++ 及其他編譯型語言撰寫，並搭配 `CMake`、`qmake`、`make` 等系統建構的應用程式。用在 Qt 應用程式時，它也可以一併打包執行程式所需的最小 Qt 子集合。

![](https://user-images.githubusercontent.com/2480569/34471167-d44bd55e-ef41-11e7-941e-e091a83cae38.png)

## 與 macdeployqt 的差異

這個工具的概念是以 Qt Toolkit 工具程式中的 [Mac Deployment Tool](https://doc.qt.io/qt-5/macos-deployment.html#macdeploy) `macdeployqt` 為基礎，但其邏輯略有不同，並加入 Linux 所需的其他工具。

* 在 macOS 上會產生 `.app` bundle；在這裡則會為 Linux 產生 [AppDir](http://rox.sourceforge.net/desktop/AppDirs.html)
* 在 macOS 上會產生 `.dmg` 磁碟映像；在這裡則會為 Linux 產生 [AppImage](http://appimage.org/)，它和 dmg 類似，但不是只開啟桌面視窗，而是直接執行其中包含的應用程式

## 關於二進位相容性

__若要產出可在多種目標系統上執行的二進位檔，請在目前仍受支援且最舊的建置系統上進行建置。__ 目前團隊的目標、測試與支援環境，就是仍受支援版本中最舊的 Ubuntu 發行版。

我們建議以目前仍受支援且最舊的 Ubuntu LTS 為目標，在該系統上建置你的應用程式。這麼做產生的二進位檔通常可以在更新的系統上執行（Ubuntu 與其他發行版皆然），但不保證能在更舊的系統上執行。

`linuxdeployqt` 會拒絕在比目前仍受支援且最舊的 Ubuntu LTS 還新的系統上運作，因為我們希望鼓勵開發者以能在所有仍受支援發行版上執行的方式來建置應用程式。關於 Ubuntu LTS 支援週期的概覽，請參考 https://wiki.ubuntu.com/Releases。若你確實必須在比目前仍受支援且最舊的 Ubuntu LTS 更新的建置系統上建置應用程式，可以考慮改用 go-appimage 的 `appimagetool -s deploy`（與 `linuxdeployqt` 不同，它會打包 _所有_ 函式庫）。

`linuxdeployqt` 並未包含針對 Wayland 的特殊因應措施，而 Wayland 目前會破壞許多行為。若想獲得最佳結果，請不要使用 Wayland。

## 安裝

請從 [Releases](https://github.com/probonopd/linuxdeployqt/releases) 頁面下載 __linuxdeployqt-x86_64.AppImage__，並執行 `chmod a+x`。如果你想改為從原始碼建置 `linuxdeployqt`，請參閱 [BUILDING.md](https://github.com/probonopd/linuxdeployqt/blob/master/BUILDING.md)。

## 使用方式

```
Usage: linuxdeployqt <app-binary|desktop file> [options]

Options:
   -always-overwrite        : 即使目標檔案已存在也照樣複製。
   -appimage                : 建立 AppImage（等同於啟用 -bundle-non-qt-libs）。
   -bundle-non-qt-libs      : 也一併打包非核心、非 Qt 的函式庫。
   -exclude-libs=<list>     : 要排除的函式庫清單，
                              以逗號分隔。
   -ignore-glob=<glob>      : 搜尋函式庫時，忽略相對於 appdir 的
                              glob 樣式。
   -executable=<path>       : 讓指定的可執行檔
                              也使用已部署的函式庫
   -executable-dir=<path>   : 讓資料夾中的所有可執行檔（遞迴）
                              也使用已部署的函式庫
   -extra-plugins=<list>    : 要額外部署的外掛清單，
                              以逗號分隔。
   -no-copy-copyright-files : 略過著作權檔案的部署。
   -no-plugins              : 略過外掛部署。
   -no-strip                : 不對二進位檔執行 `strip`。
   -no-translations         : 略過翻譯檔部署。
   -qmake=<path>            : 要使用的 qmake 可執行檔。
   -qmldir=<path>           : 掃描指定路徑中的 QML imports。
   -qmlimport=<path>        : 將指定路徑加入 QML 模組搜尋位置。
   -show-exclude-libs       : 印出排除函式庫清單。
   -verbose=<0-3>           : 0 = 不輸出，1 = 錯誤/警告（預設），
                              2 = 一般，3 = 除錯。
   -updateinformation=<update string>        : 嵌入更新資訊字串；若已安裝 zsyncmake，會產生 zsync 檔
   -version                 : 印出版本資訊後結束。

linuxdeployqt 會以應用程式作為輸入，透過複製
該應用程式使用到的 Qt 函式庫與外掛，
讓它成為自包含的部署成果。

預設情況下，它會部署目前 $PATH 中 qmake 所指向的 Qt 實例。
你可以使用 `-qmake` 參數來指定
要使用的 qmake 可執行檔。

與某個 Qt 函式庫相關的外掛會隨該函式庫一起被複製。

更多關於 Linux 部署的資訊，請參閱文件中的
"Deploying Applications on Linux" 主題。
```

#### 最簡單的範例

你需要先準備好 `AppDir` 的基本結構，大致如下：
```
└── usr
    ├── bin
    │   └── your_app
    ├── lib
    └── share
        ├── applications
        │   └── your_app.desktop
        └── icons
            └── <theme>
                └── <resolution> 
                    └── apps 
                        └── your_app.png
```
請將 `<theme>` 與 `<resolution>` 分別替換成（例如）`hicolor` 與 `256x256`；更多細節請參考 [icon theme spec](https://specifications.freedesktop.org/icon-theme-spec/icon-theme-spec-latest.html)。

`linuxdeployqt` 可以透過 desktop 檔案判斷建置所需的參數。

你的 desktop 檔案大致會長這樣：
```
[Desktop Entry]
Type=Application
Name=Amazing Qt App
Comment=The best Qt Application Ever
Exec=your_app
Icon=your_app
Categories=Office;
```

* 請注意，`Exec` 與 `Icon` 都只填寫檔名。
* 也請注意，`Icon` 項目不包含副檔名。

若想進一步了解 desktop 檔案，請參閱 [Desktop Entry Specification 1.0](https://standards.freedesktop.org/desktop-entry-spec/1.0/)。

現在你可以執行：`linuxdeployqt-continuous-x86_64.AppImage path/to/AppDir/usr/share/applications/your_app.desktop`

若要查看更完整的範例，請參考下方關於搭配 Travis CI 使用 linuxdeployqt 的說明。

#### 檢查函式庫是否已納入

請在 Qt Creator 中開啟並建置你的應用程式，然後從命令列執行，並使用 `ldd` 檢查它，以確定正確的函式庫從正確的位置被載入，因為 `linuxdeployqt` 內部會使用 `ldd` 判斷該從哪裡複製函式庫到 bundle 中。

#### QMake 設定

__重要：__ 預設情況下，`linuxdeployqt` 會部署目前 $PATH 中 qmake 所指向的 Qt 實例，因此請先確認它是正確的那一個。在執行 `linuxdeployqt` 之前，請先像下面這樣確認 qmake 找到的是你想要打包的 Qt：

```
qmake -v

QMake version 3.0
Using Qt version 5.7.0 in /tmp/.mount_QtCreator-5.7.0-x86_64/5.7/gcc_64/lib
```

如果這裡顯示的 Qt 路徑不是你想打包的那個，請調整你的 `$PATH`，讓它找到正確的 `qmake`。

或者，也可以直接使用 `-qmake` 命令列參數來指定要使用的 qmake 可執行檔。

#### 移除不必要的檔案

在執行 linuxdeployqt 之前，建議先從建置目錄中刪除你不想一起發佈的多餘檔案。這些檔案可能是在建置過程中自動產生的。你可以像下面這樣刪除它們：

```
find $HOME/build-*-*_Qt_* \( -name "moc_*" -or -name "*.o" -or -name "qrc_*" -or -name "Makefile*" -or -name "*.a" \) -exec rm {} \;
```

或者，你也可以使用 `$DESTDIR`。

#### 加入圖示與圖示主題支援

若要啟用圖示與圖示主題支援，執行 `linuxdeployqt` 時必須把 `iconengines` 當作額外的 Qt 外掛加入。為了讓應用程式能找到系統主題圖示，還需要一併加入 `libqgtk3.so` 平台主題：

`-extra-plugins=iconengines,platformthemes/libqgtk3.so`

#### 加入額外的 Qt 外掛

如果你需要工具原本不會部署的其他外掛（原因可能很多），可以使用 `-extra-plugins` 參數，並以逗號分隔方式列出外掛清單。
實際部署的外掛，會來自 `qmake -v` 所指向的 Qt 安裝路徑。
你可以部署整個外掛目錄、特定目錄，或兩者混用。

使用範例：

1. `-extra-plugins=sqldrivers/libqmsql.so,iconengines/libqsvgicon.so`  
2. `-extra-plugins=sqldrivers,iconengines/libqsvgicon.so`  
3. `-extra-plugins=sqldrivers,iconengines,mediaservice,gamepads`

#### 處理 Qt 函式庫 infix

如果你在設定 Qt 時使用了 `-qtlibinfix` 參數來準備自訂的 Qt 發行版（因此會產生像 `libQt5CoreCustom.so` 這樣的函式庫名稱），那麼在呼叫 `linuxdeployqt` 時也必須明確帶上這個 infix。舉例來說，假設我們在設定發行版時使用的 infix 是 `Custom`。

在 Qt 建置鏈中：`configure -qtlibinfix "Custom" [...]`。這會產生像 `libQt5CoreCustom.so` 這樣的 Qt 函式庫（.so）

因此，在呼叫 `linuxdeployqt` 時：`linuxdeployqt [...] -qtlibinfix "Custom" [...]`。

如果你沒有帶上這個 infix，`linuxdeployqt` 將無法偵測到 Qt Core 與 Widgets 函式庫。

### 修正 "make: Nothing to be done for 'install'"

如果 `qmake` 不允許 `make install`，或沒有安裝 desktop 檔與圖示，那麼你就需要修改 `.pro` 檔，作法可參考 https://github.com/probonopd/FeedTheMonkey/blob/master/FeedTheMonkey.pro。

[這裡](https://github.com/ilia3101/MLV-App/issues/17#issuecomment-393507203) 還有另一個簡單範例。

在 Unix 世界中，使用建置工具安裝應用程式與函式庫是很常見的做法，例如直接執行 `make install`。因此，`qmake` 有所謂 install set 的概念，也就是一個描述專案某部分應如何安裝的物件。

請參閱 http://doc.qt.io/qt-5/qmake-advanced-usage.html 中的 "Installing Files" 章節。

### 對於使用 CMake、autotools，或 meson 搭配 ninja，而不是 qmake 的專案

```
  - make INSTALL_ROOT=appdir install ; find appdir/
```

__CMake__ 則改用 `DESTDIR`：

```
  - cmake . -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr
  - make -j$(nproc)
  - make DESTDIR=appdir -j$(nproc) install ; find appdir/
```

有些應用程式習慣依賴比目前仍受支援發行版所附版本更新的 CMake。遇到這種情況時，可以用下面的方式安裝較新的 CMake：

```
  - sudo rm -rf /usr/bin/cmake /usr/local/cmake-* /usr/local/bin/cmake || true # Needed on Travis CI; don't do this on other systems!
  - wget "https://github.com/Kitware/CMake/releases/download/v3.13.2/cmake-3.13.2-Linux-x86_64.tar.gz" ; sudo tar xf  cmake*.tar.gz --strip-components=1 -C /usr
```

在某些情況下，也可能需要在 `cmake` 指令中額外加上 `-DCMAKE_INSTALL_LIBDIR=/usr/lib`。

__autotools__（那個會花掉寶貴數分鐘一直在 "checking..." 的老古董）也需要 `DESTDIR`，但它堅持要絕對路徑，因此我們可以用 readlink 提供給它：

```
  - ./configure --prefix=/usr
  - make -j$(nproc)
  - make install DESTDIR=$(readlink -f appdir) ; find appdir/
```

如果你遇到下面這段，請特別留意：

```
qmake PREFIX=/usr CONFIG+=use_qt_paths
```

這裡必須移除 `CONFIG+=use_qt_paths`，否則在使用 beineri ppa 時，它會把所有東西安裝到 `/opt/qt58` 下的 Qt 安裝路徑。

唯一的例外，是你正在建置 Qt 函式庫，而這些函式庫本來就 _應該_ 安裝到你系統上 Qt 所在的位置，之後 `linuxdeployqt` 也會從那裡將其納入。

__meson 搭配 ninja__ [看起來](https://github.com/openAVproductions/openAV-Luppp/pull/270/commits/fa160a46d908e57b2c5b7bdb47cb5a089e08c212) 會需要：

```
  - meson --prefix /usr build
  - ninja -C build
  - DESTDIR=./appdir ninja -C build install ; find build/appdir
```

### 使用發行版套件中的 Qt 時

在 Ubuntu 14.04 上，若你使用的是發行版套件，則需要傳入 `-qmake=/usr/lib/x86_64-linux-gnu/qt5/bin/qmake`。

### 關於 DESTDIR

根據 https://dwheeler.com/essays/automating-destdir.html，

> Automating DESTDIR can be a pain, so it’s best if the program supports it to start with; my package Auto-DESTDIR can automatically support DESTDIR in some cases if the program installation does not support it to begin with.

更多資訊也可參考 https://www.gnu.org/prep/standards/html_node/DESTDIR.html。

### 在 GitHub 上送出 Pull Request

`linuxdeployqt` 很適合上游應用程式專案快速且低成本地將軟體以二進位形式發佈給 Linux 使用者。如果你希望某個應用程式採用 `linuxdeployqt`，那麼送出 Pull Request 可能是促使上游專案考慮導入它的方法。你可以使用以下 Pull Request 範本文字，但務必依實際專案內容自行調整。

```
這個 PR 一旦合併，將會在每次 `git push` 時於 [Travis CI](https://travis-ci.org/) 上編譯此應用程式，並把 [AppImage](http://appimage.org/) 上傳到你的 GitHub Releases 頁面。

提供 [AppImage](http://appimage.org/) 至少會帶來以下優點：
- 以 AppImage 封裝的應用程式可在許多發行版上執行（包含 Ubuntu、Fedora、openSUSE、CentOS、elementaryOS、Linux Mint 等）
- 一個 App = 一個檔案 = 對使用者超級簡單：只要下載單一 AppImage 檔案、[賦予可執行權限](http://discourse.appimage.org/t/how-to-make-an-appimage-executable/80)後即可執行
- 不需要解壓縮或安裝
- 不需要 root 權限
- 不會變更系統函式庫
- 開箱即用，不需要另外安裝執行環境
- 可選擇與桌面環境整合（透過 `appimaged`）
- 可選擇支援二進位增量更新，例如持續建置時只下載二進位差異，可搭配 AppImageUpdate 使用
- 可選擇使用 GPG2 為 AppImage 簽章（簽章包含在檔案內）
- 可在 Live ISO 上運作
- 在多重開機不同發行版時，可共用同一份 AppImage
- 可列入 [AppImageHub](https://appimage.github.io/) 這個集中式 AppImage 目錄
- 可搭配 `--appimage-extract` 參數，當成自解壓縮封存檔使用
- 不需要套件庫，適合／最佳化於氣隙（離線）環境
- 去中心化

[這裡有一份總覽](https://appimage.github.io/apps)，列出了已經提供上游官方 AppImage 的專案。

__請注意：__ 若要讓這個流程正常運作，你需要在 Travis CI 中設定 `GITHUB_TOKEN`；請參考 https://github.com/probonopd/uploadtool。
如果你希望在專案歷史中只看到一筆 Pull Request 紀錄，請在你的儲存庫啟用 [這項 GitHub 功能](https://help.github.com/articles/configuring-commit-squashing-for-pull-requests/)。它能讓你在合併時壓縮（合併）多個 commits。

如果你有任何問題，AppImage 開發者們在 irc.freenode.net 的 #AppImage 頻道上。
```

## 使用 linuxdeployqt 的專案

以下專案已使用 [Travis CI](http://travis-ci.org/) 與 linuxdeployqt 來提供其建置產生的 AppImage：
- https://github.com/probonopd/ImageMagick
- https://github.com/Subsurface-divelog/subsurface/
- https://github.com/jimevins/glabels-qt
- https://travis-ci.org/NeoTheFox/RepRaptor
- https://github.com/electronpass/electronpass-desktop
- https://github.com/lirios/browser
- https://github.com/jeena/FeedTheMonkey
- https://github.com/labsquare/fastQt/
- https://github.com/sqlitebrowser/sqlitebrowser/
- https://github.com/neuro-sys/tumblr-downloader-client
- https://github.com/LongSoft/UEFITool
- https://github.com/dannagle/PacketSender
- https://github.com/nuttyartist/notes
- https://github.com/leozide/leocad/
- https://github.com/Blinkinlabs/PatternPaint
- https://github.com/fathomssen/redtimer
- https://github.com/coryo/amphetype2
- https://github.com/chkmue/MyQtTravisTemplateProject
- https://github.com/chkmue/qttravisCI_1
- https://github.com/eteran/edb-debugger
- https://github.com/crapp/labpowerqt/
- https://github.com/probonopd/linuxdeployqt/（當然也包含它自己 ;-)）
- https://github.com/xdgurl/xdgurl
- https://github.com/QNapi/qnapi
- https://github.com/m-o-s-t-a-f-a/dana
- https://github.com/patrickelectric/mini-qml
- https://github.com/vaibhavpandeyvpz/apkstudio

以下專案已使用 GitHub Actions 與 linuxdeployqt 來提供其建置產生的 AppImage：
- https://github.com/pbek/QOwnNotes ([build-release.yml](https://github.com/pbek/QOwnNotes/blob/develop/.github/workflows/build-release.yml))
- https://github.com/bjorn/tiled/ ([workflow](https://github.com/bjorn/tiled/blob/master/.github/workflows/packages.yml))

這個專案已在自訂 Jenkins workflow 中使用 linuxdeployqt：
- https://github.com/appimage-packages/

這個 GitHub 範本會在 GitHub CI Action 中呼叫 linuxdeployqt：
- https://github.com/219-design/qt-qml-project-template-with-ci

以下專案已使用 linuxdeployqt：
- Autodesk EAGLE for Linux http://www.autodesk.com/products/eagle/free-download
- https://github.com/evpo/EncryptPad
- https://github.com/grahamrow/Muview2
- https://github.com/freemountain/quark/
- https://github.com/Mr0815/geraetepruefung/

GitLab 上的這個專案使用了 linuxdeployqt：

- https://gitlab.com/rpdev/opentodolist

這個專案已被證明可以成功使用 linuxdeployqt 打包：

- https://gitlab.com/rpdev/opentodolist/issues/96

## 貢獻

一個很棒的貢獻方式，是依照上述說明，向你希望導入 linuxdeployqt 的應用程式專案送出 Pull Request。也歡迎你直接參與 linuxdeployqt 本身的開發。請透過 [forum](http://discourse.appimage.org/t/linuxdeployqt-new-linux-deployment-tool-for-qt/57)、GitHub issues 或 Pull Requests 討論。

## 聯絡方式

開發者們位於 irc.freenode.net 的 #AppImage 頻道

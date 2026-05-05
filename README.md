# RIME 郑码 鄭碼（rime-zhengma） -- Zhengma input method schema

配方： ℞ a5corpii/rime-zhengma

## 說明

此鄭碼（郑码）方案集需要 [RIME | 中州韵输入法引擎](https://rime.im/)

碼表源自 `github.com:Openvingen/rime-zhengma`，

僅提供相應碼表和最基礎配置，更多功能請自定義設定。

### 安静郑码码表

zhengma.dict.yaml

### 极点超集郑码码表

zmjd.dict.yaml

### 单字郑码码表

zmb.dict.yaml

### 巨集郑码码表，包含极点超集郑码，并引入60萬左右[清华大学开放中文词库](http://thuocl.thunlp.org/)，供有需要的选择，词库已按词频排序。

zmbig.dict.yaml


## 安裝

安裝 [東風破](https://github.com/rime/plum) 後使用
口令： `bash rime-install a5corpii/rime-zhengma`

### 通用方式

安裝 [RIME](https://rime.im/) 後，複製碼表到用戶目錄，重新部署生效。

部署位置：

#### Windows 10+

```
    %APPDATA%\Rime
```

#### Mac OSX

```
    ~/Library/Rime
```

#### Linux

##### ibus-rime:

```
    ~/.config/ibus/rime
```

##### fcitx-rime:

```
    ~/.config/fcitx/rime
```

##### fcitx5-rime:

```
    ~/.local/share/fcitx5/rime
```

## 使用

修改`zhengma.schema.yaml`文件`translator/dictionary: dict`中dict爲相應碼表名稱。

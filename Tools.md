# Tools

***

## create_convert_sh.py

### 目的

高精細画像をpyramid tif画像に一括変換する

### 使い方

```sh
cd dataset/src/tools
python3 create_convert_sh.py /home/srcimages/abc /home/images/abc abc.sh
```

***

## get_extra_metadata.py

### 目的

Omeka APIを使って、メタデータ「rdfs:seeAlso」や「foaf:thumbnail」を取得する

（Omekaのアイテム詳細画面の下部右に表示されるライセンス、URL、マニフェストURIアイコンなどが表示されていないので設定する）

### 使い方

```sh
cd dataset/src/tools
python3 get_extra_metadata.py （○○.csv） （itemsetのID※数字）
```

***

## get_private_metadata.py

### 目的

Omeka APIを使って、**非公開のリソースを含む**、メタデータ「rdfs:seeAlso」や「foaf:thumbnail」を取得する

（Omekaのアイテム詳細画面の下部右に表示されるライセンス、URL、マニフェストURIアイコンなどが表示されていないので設定する）

### 使い方

```sh
cd dataset/src/tools
python3 get_private_metadata.py （○○.csv） （itemsetのID※数字） （key_identity） （key_credential）
```

### 備考

key_identity, key_credentialはOmekaの管理画面 > ユーザ > API keysから取得する

***

## list_files.py

### 目的

任意のフォルダ内のファイルの一覧を再起的に取得する

### 使い方

```sh
cd dataset/src/tools
python3 list_files.py （対象ディレクトリへのパス） （出力ファイル（.csv）へのパス）
```

# 1. 概要

- 前田くんがまとめてくれた [**Laravel 環境のセットアップ手順**](https://github.com/otTATto/TanksG/pull/18) を，ここにもまとめておきます
- 主に Windows の説明を補強してあります
- また，同様の内容を [**【TanksG】Laravel 環境構築と使用手順** - Notion](https://tato-tato.notion.site/TanksG-Laravel-1552affd0092806d9e32dcce8d8af833?pvs=4) にも公開しています

# 2. セットアップ手順

1. **ディレクトリの移動**
    
    ```bash
    cd laravel/blog
    ```
    
2. **Composer の依存関係インストール**
    
    ```bash
    composer install
    ```
    
3. **`.env` ファイルの作成**
    
    ```bash
    cp .env.example .env
    ```
    
4. **`.env` ファイルの編集**
    
    作成した `.env` ファイルを開き，`DB_DATABASE=laravel` を以下のように変更してください．
    
    ```bash
    DB_DATABASE=blog
    ```
    
5. **MySQL サーバーの起動**
    - Windows の場合
        1. **XAMMP Control Panel** を開きます
            
            ![%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_(3948)](https://github.com/user-attachments/assets/439d3f14-1aa3-4891-b2a0-b8bac1bd9f1d)
            
        2. Module が MySQL となっている行の Actions の **Start ボタン**を押下してください

                    
            ![%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_(3949)](https://github.com/user-attachments/assets/9966322f-e98a-4d67-9b6f-59cda449c2b6)
            
        3. **Port 番号**が表示されていれば OK です

            ![%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_(3950)](https://github.com/user-attachments/assets/db2f1453-6d25-461e-98bc-1129e4b72c83)
            
    - Mac の場合
        
        ```bash
        mysql.server start
        ```
        
6. **データベースの作成**
    - Windows の場合
        1. **XAMMP Control Panel** から **Shell ボタン**を押下します
        2. すると **XAMPP for Windows** という名前の CLI が立ち上がります
        3. その CLI に次を打ち込んで，MariaDB（MySQL）にログインします
            
            ```bash
            mysql -u root
            ```
            
        4. つづいて `blog` データベースを作成します
            
            ```sql
            CREATE DATABASE blog;
            ```
            
        5. 使用するデータベースを切り替えます
            
            ```sql
            USE blog;
            ```
            
            すると以下のように `(none)` が `blog` に変わります

            ![%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_(3954)](https://github.com/user-attachments/assets/00952317-8b99-40fe-b4ab-79f0878fd4d0)
            
        6. この状態で以下を実行すると `blog` データベース内のテーブル名を一覧できますが，まだひとつもテーブルが存在しないと思います
            
            ```sql
            SHOW TABLES;
            ```
            
    - Mac の場合
        
        MySQL サーバー起動後，`blog` データベースを作成してください
        
7. **データベースのマイグレーション**
    
    ```bash
    php artisan migrate
    ```
    
    上記を実行したあと，問題なくマイグレートできたかどうか，以下の手順で確認しましょう
    
    - Windows の場合
        
        上記のコマンドを実行した状態で，もう一度 `SHOW TABLES;` を実行すれば，今度はテーブルが作成されているのが分かると思います

        ![%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_(3955)](https://github.com/user-attachments/assets/808bf694-a75d-49e0-a8e4-eed253d289f6)
        
8. **データベースのシーディング**
    
    以下を実行して，データベースのいくつかのテーブルに初期値を格納します
    
    ```bash
    php artisan db:seed
    ```
    
    - 既にテーブルに値が格納されていて，上手くシーディングできない場合
        
        MySQL で以下の手順を実行して，データベースを消してから，もう一度マイグレーションし，シーディングを実行してください
        
        1. USE を解除するコマンドがないため，一度ログアウトする
            
            ```sql
            exit
            ```
            
        2. もう一度ログインする
            
            ```bash
            mysql -u root
            ```
            
        3. `blog` データベースを削除する
            
            ```sql
            DROP DATABASE blog;
            ```
            
        4. 改めて `blog` データベースを作成する
            
            ```sql
            CREATE DATABASE blog;
            ```
            
        5. 「**7. データベースのマイグレーション**」 および 「**8. データベースのシーディング**」 をもう一度実行する
9. **Laravel 開発サーバーの起動**
    - Windows の場合
        
        ```bash
        php artisan serve
        ```
        
        ![%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_(3957)](https://github.com/user-attachments/assets/850a407a-b90c-42f5-b06e-8f441d2a5521)
        
        ここで表示される URL（上記画像の場合は [http://127.0.0.1:8000](http://127.0.0.1:8000) ）あるいは `127.0.0.1` を `localhost` に変えたもの（上記画像の場合は [http://localhost:8000](http://localhost:8000/) ）にアクセスすると，
        
    - Mac の場合
        
        
10. **シーディングされた管理者アカウントでログイン**
    
    シーディングが正しく行えている場合，デバッグ用に管理者権限を持つ以下のアカウントでログインできます
    
    - メールアドレス
        
        > admin@example.com
        > 
    - パスワード
        
        > adminadmin
        > 
    
    ![%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_(3958)](https://github.com/user-attachments/assets/10b62e48-5a87-4294-8b40-e418fa070788)
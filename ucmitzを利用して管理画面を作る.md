独自の Webアプリケーションを ucmitz を利用して開発すると、簡単にログイン認証付きのリッチな管理画面を作成することができます。

　
### Controller の配置

管理画面を実装する Controller は、`Admin` ディレクトリ内に配置します。

また、 `BcAdminAppController` を継承します。

```php
// /src/Controller/Admin/YourController.php

namespace App\Controller\Admin;
class YourController extends \BaserCore\Controller\Admin\BcAdminAppController
{
    public function index()
    {

    }
}
```

　
### Template の配置

管理画面を実装する Template は、`Admin` ディレクトリ内に配置します。

```php
/templates/Admin/Your/index.php
```

　
### 表示を確認

`https://your-host-name/baser/admin/your/index` でアクセスできます。　

プラグインの場合は次のようなURLとなります。

`https://your-host-name/baser/admin/your-plguin/your/index`

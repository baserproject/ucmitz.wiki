ucmitz を利用すると、簡単に認証がかかったリッチな管理画面を作成することができます。

　　
## Controller の配置と変更

管理画面を実装する Controller は、`Admin` ディレクトリ内に配置します。

また、 `BcAdminAppController` を継承します。
```php
/src/Controller/Admin/YourController.php
class YourController extends BaserCore\Controller\Admin\BcAdminAppController
{
}
```
　
## Template の配置

管理画面を実装する Template は、`Admin` ディレクトリ内に配置します。

```php
/src/template/Admin/YourController/action_name.php
```

　
## 表示を確認

`https://host/baser/admin/controller_name/action_name` でアクセスできます。

　


# Agular Framework

## [メモ](Angular-Memo)

## Route

### ルート定義
    const routes: Routes = [
        {path: 'pathname', component: SomeComponent },
        {path: 'pathname', component: SomeComponent },
    ]

### ルート取り込み

`app.module.ts`に

    imports : [ RouterModule.forRoot(routes)]

### ルートコンポネント表示

    <router-outlet></router-outlet>

### ルート遷移

    <a routerLink="/pathname">XXX</a>
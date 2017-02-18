[HTTPルーティング 5.1 Laravel](https://readouble.com/laravel/5.1/ja/routing.html)
## 基本操作

```php
Route::get('/', function () {
    return "HELLO";
});

Route::get('/start', function () {
    return "start";
});

// パラメーター
Route::get('/user/{name}', function ($name) {
    return "HELLO $name";
});

// パラメーター制限
// no?とするとなくてもおｋという意味になる
Route::get('/test/{no?}', function ($no = 1) {
    return "HELLO $no";
})
->where('no', '[0-9]');

// 名前付きルート
Route::get('/magic', [
    'as' => 'magical.route',
    function() {
        return 'マジカルララベル';
    }
]);

// URLを取得する
// http://localhost:8888/magic
Route::get('magic-link',
    function() {
        return route('magical.route');
});

Route::get('world/{name?}', [
    'as' => 'the.world',
    function($userName = '世界') {
        return $userName. "さん";
    }
]);

Route::get('/world-link', function() {
    $userName = 'DIO';
    return route('the.world', [$userName]);
});

// Log
Route::get('/text', function() {
    Log::info('例1-1: テキストを返す');
    return '晩御飯';
});

// JSON
Route::get('/json', function(){
    Log::debug('例1-2: 配列を返す');
    return [
        'result' => 'OK',
        'data' => [
            'id' => 7,
            'message' => 'Tomorrow night will be a steak',
            'now' => new DateTime,
        ]
    ];
});

// 404
Route::get('notfound', function(){
    App::abort(404);
});

Route::post('/err', function(){
    return Response::json([
       'result' => 'NG',
        'messages' => '引数を設定してください',
    ], 400);
});
```

## GROUP
```php
Route::group(['prefix' => 'todos'], function() {
    Route::get('', [
        'as' => 'todos.index',
        'users' => 'TodosController@index',
    ]);

    Route::post('', [
        'as' => 'todos.store',
        'users' => 'TodosController@store',
    ]);

    Route::post('{id}/update', [
        'as' => 'todos.update',
        'users' => 'TodosController@update',
    ]);

    Route::put('{id}/title', [
        'as' => 'todos.update-title',
        'users' => 'TodosController@ajaxUpdateTitle',
    ]);

    Route::post('{id}/delete', [
        'as' => 'todos.delete',
        'users' => 'TodosController@delete',
    ]);

    Route::post('{id}/restore', [
        'as' => 'todos.restore',
        'users' => 'TodosController@restore',
    ]);
});
```
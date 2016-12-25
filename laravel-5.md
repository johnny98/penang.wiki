### Class 'input' not found

http://stackoverflow.com/questions/31696679/laravel-5-class-input-not-found

### soft delete
 penang/database/xx.php
add "del_flg" table on migration

penang/app/Http/Auth/UserController.php
 public funcion index()
{
***
$query->where('del_flg',0);
***

}

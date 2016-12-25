### Class 'input' not found

http://stackoverflow.com/questions/31696679/laravel-5-class-input-not-found

### soft delete
 penang/database/xx.php <br>
add "del_flg" table on migration

penang/app/Http/Auth/UserController.php<br><br>
 public funcion index()<br>
{<br>
$query->where('del_flg',0);<br>
}

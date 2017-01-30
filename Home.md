# **Welcome to Laravel Audit Trail Logger**

This logger is tied up on the laravel model. This will insert logs on database once you call log($action,$user_id=null) function.
It will use the user_id on either authenticated users using Laravel Auth or defined $user_id. If you choose to leave the $user_id blank. It will check if the user is authenticated or else it will throw an exception.

## **Requirements**

* Laravel 5+
* PHP 5.4+

## **Installation**

composer require deeptruth/phpauditlogger

## **Configuration**

### **Add the following service provider in config/app.php providers**

Deeptruth\PhpAuditLogger\AuditLogServiceProvider::class

### **Add the following service provider in config/app.php alias**

'AuditLog' => Deeptruth\PhpAuditLogger\Facade\AuditLog::class

### **Publish all configurations and migrations**
php artisan vendor:publish --provider="Deeptruth\PhpAuditLogger\AuditLogServiceProvider"

### **Migrate database**
php artisan migrate

### **Require Logger trait in model**
use Deeptruth\PhpAuditLogger\Traits\AuditLogTrait;

## **Example using Model**

### **Use trait inside the model**
use AuditLogTrait;

Ex.

use Deeptruth\PhpAuditLogger\Traits\AuditLogTrait;

class User extends Authenticatable
{
	use AuditLogTrait;

	/**
	 * The attributes that are mass assignable.
	 *
	 * @var array
	 */
	protected $fillable = [
	    'name', 'email', 'password',
	];

	/**
	 * The attributes that should be hidden for arrays.
	 *
	 * @var array
	 */
	protected $hidden = [
	    'password', 'remember_token',
	];
}

### **Example usage of logger using laravel Auth session**

$user = User::find(3);

$user->log("This is a test log");

### **Example usage of logger without using laravel Auth session**
$user->log("This is a test log",3);

Ex.

        user = User::find(1);
	$user->name = "Aaron Tolentino";
	$user->email = "aarontolentino123". rand(123123123,123123) ."@gmail.com";
	$user->password = bcrypt("NWP@ssw0rd");

	**$user->log_old_new_value = true;**

	$user->save();

	$user->log("Update User");

### **Example using method that returns non model. You can instantiate auditlogger manually and use its function**

$log = new AuditLog();

$log->id = 1;

$log->old_value = "test";

$log->new_value = "test2";

$log->log("Updatetest",2); //first parameter is the description, 2nd parameter is the user id. Leave the second parameter if you use the laravel Auth.

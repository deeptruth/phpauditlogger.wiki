# **Welcome to Laravel Audit Trail Logger**

This logger is tied up on the laravel model.


### **publish all configurations and migrations**
php artisan vendor:publish --provider="Deeptruth\PhpAuditLogger\AuditLogServiceProvider"

### **require Logger trait in model**
use Deeptruth\PhpAuditLogger\Traits\AuditLogTrait;

### **Use inside the model**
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

### **Example usage of logger with session**

$user = User::find(3);

$user->log("This is a test log");

### **Example usage of logger without session**
$user->log("This is a test log",3);
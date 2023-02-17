# Generating a Laravel Sanctum Token

To generate a bearer token using Laravel Sanctum, you can follow these steps:

First, make sure that you have installed Laravel Sanctum in your Laravel application. You can install it using Composer by running the following command in your terminal:

```
composer require laravel/sanctum
```

Next, you need to configure your Laravel application to use Sanctum. To do this, you need to add the Sanctum middleware to your api middleware group in the app/Http/Kernel.php file:
```
'api' => [
    \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
    'throttle:api',
    \Illuminate\Routing\Middleware\SubstituteBindings::class,
],
```

Once you have configured Sanctum, you can create a new API route to generate the bearer token. For example, you can create a route like this in your routes/api.php file:

```
Route::post('/token', function (Request $request) {
    $user = App\Models\User::where('email', $request->email)->first();
    if (! $user || ! Hash::check($request->password, $user->password)) {
        return response()->json(['message' => 'Invalid credentials'], 401);
    }
    $token = $user->createToken('auth_token')->plainTextToken;
    return ['access_token' => $token];
});
```

This route will accept a POST request with the user's email and password and will return a JSON response with the access token. You can test this route using a tool like Postman or cURL.

```
$ curl -X POST -H "Content-Type: application/json" -d '{"email":"user@example.com","password":"password123"}' http://your-app.test/api/token
{"access_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImI2MTRiNGE3MGI0N2M4NzI4ZmRkZTE4YjY4YzA5ZTU3ZGFlNzA5OWY0NTQzZGQ1NTYwYjkyMmI5MzNkMmJkYzQ2NjViMjE1MzNhNmNjIn0.eyJhdWQiOiI1IiwianRpIjoiYjYxNGI0YTcwYjQ3Yzg3MjhmZGRlMThiNjhjMDllNTdkYWU3MDk5ZjQ1NDNkZDU1NjBiOTIyYjkzM2QyYmRjNDY2NWIyMTUzM2E2Y2MiLCJpYXQiOjE2MzAyMDUyMDUsIm5iZiI6MTYzMDIwNTIwNSwiZXhwIjoxNjMxNzQxMjA1LCJzdWIiOiIxIiwic2NvcGVzIjpbXX0.HOxRr5vrCEbEG0r3zLHdQfcnpGNtC7wYIdDvBxdZpsStb06n9zPVQTf2usC1zNnUGL-OCpNPTwNlEGgkiZPSwsjZ5F9r5r5swiLax
```

You can create a console command in your Laravel application to generate a bearer token using Laravel Sanctum. Here's an example of how you can create a console command to generate a token:

Run the following command in your terminal to create a new console command:

```
php artisan make:command GenerateTokenCommand --command="token:generate"
```

This will create a new file called GenerateTokenCommand.php in the app/Console/Commands directory. Open this file and replace the handle() method with the following code:

```
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Hash;
use Laravel\Sanctum\PersonalAccessToken;
use App\Models\User;

class GenerateTokenCommand extends Command
{
    protected $signature = 'token:generate {--auth : Generate auth token}';

    protected $description = 'Generate a new personal access token or auth token';

    public function handle()
    {
        $auth = $this->option('auth');// generate an auth token
        $email = $this->ask('Enter your email address');
        $password = $this->secret('Enter your password');

        $user = User::where('email', $email)->first();

        if (! $user || ! Hash::check($password, $user->password)) {
            $this->error('Invalid credentials');
            return;
        }

        if ( $auth ) {
            // Generate an auth token
            $token = $user->createToken('auth_token')->plainTextToken;
        } else {
            // Generate a personal access token
            $token = $user->createToken('Personal Access Token')->plainTextToken;
        }
        $this->info("Token: {$token}");
    }
}
```

This console command will prompt the user for their email and password, validate the credentials, and generate a personal access token for the user using Laravel Sanctum. The token will be outputted to the console.

To use this console command, you can run the following command in your terminal:

```
php artisan token:generate
```

This will run the GenerateTokenCommand and prompt the user for their email and password. After entering their credentials, the command will generate a personal access token and output it to the console.

## Overview

### Disclaimer
This documentation is intended to make the first steps in laravel simple, so that you can get right into practice.

_**It is not intended to replace the official [documentation](https://laravel.com/docs/10.x)**_, a tool that remains essential for learning and studying this technology thoroughly.

Along with the official documentation, [here](https://laravel.com/api/10.x/index.html) is the list of laravel APIs.

## Installation
### Requirements
The requirements for getting started with laravel are:
* PHP
* Composer

Once you have installed the necessary packages, you can create a new project with composer, using the following command:

    composer create-project laravel/laravel project_name

You don't have to do anything else.

In order to start working on the new project, you can start the local Laravel server. Place yourself in the project directory, and run the following command:

    php artisan serve

you can also specify the host and port directly, like this:

    php artisan serve --host={host} --port={port}

## Structure

The first thing that jumps out at you when you start working with Laravel is the directory structure of your project, which can be quite overwhelming.

To begin with, it can be useful to break down these directories following the **MVC** (_Model, View and Control_) pattern.

### Models
When we talk about Models, the directories and files that main we will be dealing with are:
* `.env` -> in order to make the connection to the database, whatever it is, you need to edit this file with the correct information:

      DB_CONNECTION={mysql,sqlite,pgsql,sqlsrv}
      DB_HOST={db_host}
      DB_PORT={db_port}
      DB_DATABASE={db_name}
      DB_USERNAME={db_user}
      DB_PASSWORD={db_user_password}
* `app/Models` -> where the data models we will have to work with are defined. To create a new model, the command is as follows:

      php artisan make:model ModelName
* `database/migrations` -> where the migrations are created, which are the files that contain the sets of operations to define the structure of the tables in the database. A kind of query chain to start organizing the database. A good practice for migration naming is as follows: `operation_model_table`. To create a new migration, the command is as follows:

      php artisan make:migration operation_model_table

* `database/factories` -> here you can configure prototypes of your models, for example specifying random or fake values to start populating the database with dummy data. To create a new factory, the command is as follows:

      php artisan make:factory FactoryName
* `database/seeders` -> to perform the operation described above, laravel relies on seeders, so we can decide which factories to use and how much dummy data to include in the database. To create a new seeder, the command is as follows:

      php artisan make:seeder SeederName
Finally, to concretely initialize the database using migrations, and if defined, factories and seeders, the following command is used:

    php artisan migrate --seed
### Views
When we talk about Views, the directories and files that main we will be dealing with are:
* `resources/views` -> here you can create and organize all Views. The convention for view names is as follows: `viewname.blade.php`, and it is also possible to further subdivide this directory, through the creation of components and partials.
    * `resources/components` -> components are useful for creating reusable modules, beyond the project, because you can assign data to each component to work with. They can only access variables locally, so it is necessary to pass the data we want to manage to the component. Components can be created directly in the directory, or through the following command, which in addition will also create a file linked to the component inside app/View:

          php artisan make:component ComponentName
          php artisan make:component Directory/ComponentName

       Here are some examples, where you can see how to pass not only variables but also attributes such as type and class:

          <x-componentName />
          <x-directory.componentName />
          <x-componentName :data1="$data1" :data2="$data2" /> or <x-componentName :$data1 :$data2 />
          <x-componentName type="type" :$data1 :$data2 class="class1 class2"/>
       In case we had passed one or more variables to the component, it will be possible to use them within the component by declaring them at the beginning of the file:

          @props(["data1", "data2"])
       To use attributes:

          <div {{ $attributes }}>
            <!-- Component content -->
          </div>
       We can also merge the classes passed to the component, with those of the component itself, like this:

          <div {{ $attributes->merge(["class" => "componentClass1 componentClass2"] }}>
            <!-- Component content -->
          </div>
       You will often need to pass additional content to your component via "slots". Component slots are rendered by echoing the `$slot` variable:

          <!-- /resources/views/components/alert.blade.php -->
 
          <div class="alert alert-danger">
            {{ $slot }}
          </div>
       We may pass content to the slot by injecting content into the component:

          <x-alert>
            <strong>Whoops!</strong> Something went wrong!
          </x-alert>
       Sometimes a component may need to render multiple different slots in different locations within the component. Let's modify our alert component to allow for the injection of a "title" slot:

          <!-- /resources/views/components/alert.blade.php -->

          <span class="alert-title">{{ $title }}</span>
 
          <div class="alert alert-danger">
            {{ $slot }}
          </div>
        You may define the content of the named slot using the `x-slot` tag. Any content not within an explicit `x-slot` tag will be passed to the component in the `$slot` variable:

          <x-alert>
            <x-slot:title>
              Server Error
            </x-slot>
 
            <strong>Whoops!</strong> Something went wrong!
          </x-alert>
     * `resources/partials` -> partials are useful for defining sections that need to be used often within different views, such as the navbar, the hero or the footer, for example. Partials share variables with relative views, thus globally. To use a partial, the syntax is as follows:

           @include("partials.partialName")
           @include("partials.directory.partialName")
* `routes/web.php` -> routes are created here, which capture requests made by the browser in case the url defined in the route matches the browser url. Routes accept the following http methods:
    
      Route::get($uri, $callback);
      Route::post($uri, $callback);
      Route::put($uri, $callback);
      Route::patch($uri, $callback);
      Route::delete($uri, $callback);
      Route::options($uri, $callback);
   You can also define a route that matches multiple methods:

      Route::match(['get', 'post'], '/', function () {
        // ...
      });
   In addition, it is possible to pick up the request by dependency injection, as follows:

      use Illuminate\Http\Request;
 
      Route::get('/users', function (Request $request) {
        // ...
      });
    If a route simply needs to return a view, without performing operations, or without having to triage the request to a controller, the following can be done:

      Route::view('/welcome', 'welcome'); //without variable
      Route::view('/welcome', 'welcome', ['name' => 'Taylor']);  //with variable

    You can handle the url parameters in this way (names do not have to coincide, as seen in the second example, since what matters is the order of declaration):
   
      Route::get('/user/{id}', function (string $id) {
        return 'User '.$id;
      });

      Route::get('/posts/{post}/comments/{comment}', function (string $postId, string $commentId) {
        // ...
      });

      Route::get('/user/{name?}', function (string $name = null) {  //optional parameter, default value = null
        return $name;
      });

      Route::get('/user/{name?}', function (string $name = 'John') {  //optional parameter, default value = "John"
        return $name;
      });

    In addition, patterns can be created to condition the parameters:

     **without helpers**

      Route::get('/user/{name}', function (string $name) {
        // ...
      })->where('name', '[A-Za-z]+');
 
      Route::get('/user/{id}', function (string $id) {
        // ...
      })->where('id', '[0-9]+');
 
      Route::get('/user/{id}/{name}', function (string $id, string $name) {
        // ...
      })->where(['id' => '[0-9]+', 'name' => '[a-z]+']);

    **with helpers**

      Route::get('/user/{id}/{name}', function (string $id, string $name) {
        // ...
      })->whereNumber('id')->whereAlpha('name');
 
      Route::get('/user/{name}', function (string $name) {
        // ...
      })->whereAlphaNumeric('name');
 
      Route::get('/user/{id}', function (string $id) {
        // ...
      })->whereUuid('id');
 
      Route::get('/user/{id}', function (string $id) {
        //
      })->whereUlid('id');
 
      Route::get('/category/{category}', function (string $category) {
        // ...
      })->whereIn('category', ['movie', 'song', 'painting']);
    Names can be assigned to routes, so that redirects can be made directly using the name defined for the route, as follows:

      Route::get('/user/profile', function () {
        // ...
      })->name('profile');

      // Generating URLs...
      $url = route('profile');
 
      // Generating Redirects...
      return redirect()->route('profile');
 
      return to_route('profile');

      ---------------------------

      Route::get('/user/{id}/profile', function (string $id) {
        // ...
      })->name('profile');

      $url = route('profile', ['id' => 1]);
    You can also group routes, allowing you to share attributes among routes in the same group, such as middleware, without then needing to define them in each individual route:
 
      Route::middleware(['first', 'second'])->group(function () {
        Route::get('/', function () {
          // Uses first & second middleware...
        });
 
        Route::get('/user/profile', function () {
          // Uses first & second middleware...
        });
      });
    As well as it is possible to group routes that need to sort requests to the same controller:

      use App\Http\Controllers\OrderController;
 
      Route::controller(OrderController::class)->group(function () {
        Route::get('/orders/{id}', 'show');
        Route::post('/orders', 'store');
      });
    Finally creating, for example, groups like this one, where we have a single controller to manage three routes, using the same "auth" middleware, which allows operations only to authenticated users:

      use App\Http\Controllers\OrderController;

      Route::controller(OrderController::class)->group(function () {
        Route::middleware("auth")->group(function () {
          Route::post('/orders/new', "store");
          Route::put('/orders/update/{id}', "update");
          Route::delete('/orders/delete/{id}', "destroy");
        });
      });
    To handle route prefixes, the following is done:

      Route::prefix('admin')->group(function () {
        Route::get('/users', function () {
          // Matches the "/admin/users" URL
        });
      });
    Laravel automatically resolves Eloquent models defined in routes or controller actions whose type-hinted variable names match a route segment name:
      
      use App\Models\User;
 
      Route::get('/users/{user}', function (User $user) {
        return $user->email;
      });
    It is also possible to define a fallback route, in case no previous route matches the incoming requests:

      Route::fallback(function () {
        // ...
      });
### Controllers
When we talk about Controllers, the directories and files that main we will be dealing with are:
* `app/Http/Controllers` -> here we will have the list of all our controllers. A best practice, usually, is to sort the request from one or more routes to a controller, rather than handling all the operations directly in the routes. A controller is created in the following way:
    
      php artisan make:controller NameController
   A controller may contain one or more methods to handle each request. An example of a controller is as follows:

      <?php
 
        namespace App\Http\Controllers;
 
        use App\Models\User;
        use Illuminate\View\View;
 
        class UserController extends Controller
        {
          /**
            * Show the profile for a given user.
          */
          public function show(string $id): View
          {
            return view('user.profile', [
              'user' => User::findOrFail($id)
            ]);
          }
        }
    With the following connected course:

      use App\Http\Controllers\UserController;
 
      Route::get('/user/{id}', [UserController::class, 'show']);
    
    When it comes to CRUD (create, read, update and delete) laravel defines the concept of a Resource Controller. Let's pretend we have to work with photos. It is created like this:

      php artisan make:controller PhotoController --resource
    This controller will automatically contain a method for each operation described above.
    The connected route will be as follows:

      use App\Http\Controllers\PhotoController;
 
      Route::resource('photos', PhotoController::class);

## Blade template

Laravel uses **Blade**, a templating engine that is based on PHP.
To use Blade simply name the file `name.blade.php`.

Here is a list of instructions available with blades:
* Displaying data -> you may display data that is passed to your Blade views by wrapping the variable in `{{ }}`. **Blade's `{{ }}` echo statements are automatically sent through PHP's htmlspecialchars function to prevent XSS attacks**:

      Hello, {{ $name }}  //with variable, escaped
      Hello, {!! $name !!}  // without variable, unescaped
      The current UNIX timestamp is {{ time() }}  //with PHP function
      Hello, @{{ name }} //inform the Blade that the expression should remain untouched (since many JavaScript frameworks also use {{ }})
* PHP directive -> you can write PHP code within the `@php` directive, so that you can define variables or functions:

      @php
        $isActive = false;
        $hasError = true;
      @endphp
* Rendering JSON -> sometimes you may pass an array to your view with the intention of rendering it as JSON in order to initialize a JavaScript variable. For example:
      
      <script>
        var app = <?php echo json_encode($array); ?>;  //without Illuminate\Support\Js::from method directive
      </script>

      <script>
        var app = {{ Illuminate\Support\Js::from($array) }};  //with Illuminate\Support\Js::from method directive. Tt will ensure that the resulting JSON is properly escaped
      </script>

      <script>
        var app = {{ Js::from($array) }};  //with Js::from method directive. Latest version istruction.
      </script>
* Verbatim directive -> if you are displaying JavaScript variables in a large portion of your template, you may wrap the HTML in the `@verbatim` directive so that you do not have to prefix each Blade echo statement with an `@` symbol:

      @verbatim
        <div class="container">
          Hello, {{ name }}.
        </div>
      @endverbatim
* IF statement -> you may construct if statements using the `@if`, `@elseif`, `@else`, and `@endif` directives. These directives function identically to their PHP counterparts:

      @if (count($records) === 1)
        I have one record!
      @elseif (count($records) > 1)
        I have multiple records!
      @else
        I don't have any records!
      @endif
* Unless directive -> blade also provides an `@unless` directive:
      
      @unless (Auth::check())
        You are not signed in.
      @endunless
* Isset and Empty directives -> the `@isset` and `@empty` directives may be used as convenient shortcuts for their respective PHP functions:
      
      @isset($records)
        // $records is defined and is not null...
      @endisset
 
      @empty($records)
        // $records is "empty"...
      @endempty
* Authentication directive -> the `@auth` and `@guest` directives may be used to quickly determine if the current user is authenticated or is a guest. If needed, you may specify the authentication guard that should be checked when using the `@auth` and `@guest` directives:

      @auth
        // The user is authenticated...
      @endauth
 
      @guest
        // The user is not authenticated...
      @endguest

      -----------------------

      @auth('admin')
        // The user is authenticated...
      @endauth
 
      @guest('admin')
        // The user is not authenticated...
      @endguest
* Production and Enviroment directive -> You may check if the application is running in the production environment using the `@production` directive, or, you may determine if the application is running in a specific environment using the `@env` directive:

      @env('staging')
        // The application is running in "staging"...
      @endenv
 
      @env(['staging', 'production'])
        // The application is running in "staging" or "production"...
      @endenv

      @production
        // Production specific content...
      @endproduction
* HasSection and SectionMissing directives -> you may determine if a template inheritance section has content using the `@hasSection` directive, and you may use the `sectionMissing` directive to determine if a section does not have content:

      @hasSection('navigation')
        <div class="pull-right">
          @yield('navigation')
        </div>
 
        <div class="clearfix"></div>
      @endif

      @sectionMissing('navigation')
        <div class="pull-right">
          @include('default-navigation')
        </div>
      @endif
* Switch statements -> switch statements can be constructed using the `@switch`, `@case`, `@break`, `@default` and `@endswitch` directives:

      @switch($i)
        @case(1)
          First case...
        @break
 
        @case(2)
          Second case...
        @break
 
        @default
          Default case...
      @endswitch
* Loops -> in addition to conditional statements, Blade provides simple directives for working with PHP's loop structures. Again, each of these directives functions identically to their PHP counterparts:

      @for ($i = 0; $i < 10; $i++)
        The current value is {{ $i }}
      @endfor
 
      @foreach ($users as $user)
        <p>This is user {{ $user->id }}</p>
      @endforeach
 
      @forelse ($users as $user)
        <li>{{ $user->name }}</li>
      @empty
        <p>No users</p>
      @endforelse
 
      @while (true)
        <p>I'm looping forever.</p>
      @endwhile
   When using loops you may also skip the current iteration or end the loop using the `@continue` and `@break` directives:
     
      @foreach ($users as $user)
        @if ($user->type == 1)
          @continue
        @endif
 
        <li>{{ $user->name }}</li>
 
        @if ($user->number == 5)
          @break
        @endif
      @endforeach
   You may also include the continuation or break condition within the directive declaration:

      @foreach ($users as $user)
        @continue($user->type == 1)
 
        <li>{{ $user->name }}</li>
 
        @break($user->number == 5)
      @endforeach
   While iterating through a foreach loop, a `$loop` variable will be available inside of your loop. This variable provides access to some useful bits of information such as the current loop index and whether this is the first or last iteration through the loop:

      @foreach ($users as $user)
        @if ($loop->first)
          This is the first iteration.
        @endif
 
        @if ($loop->last)
          This is the last iteration.
        @endif
 
        <p>This is user {{ $user->id }}</p>
       @endforeach
   If you are in a nested loop, you may access the parent loop's `$loop` variable via the `parent` property:

       @foreach ($users as $user)
         @foreach ($user->posts as $post)
           @if ($loop->parent->first)
            This is the first iteration of the parent loop.
           @endif
         @endforeach
       @endforeach
   The `$loop` variable also contains a variety of other useful properties:
    * `$loop->index` = the index of the current loop iteration (starts at 0).
    * `$loop->iteration` = the current loop iteration (starts at 1).
    * `$loop->remaining` = the iterations remaining in the loop.
    * `$loop->count` = the total number of items in the array being iterated.
    * `$loop->first` = whether this is the first iteration through the loop.
    * `$loop->last` = whether this is the last iteration through the loop.
    * `$loop->even` = whether this is an even iteration through the loop.
    * `$loop->odd` = whether this is an odd iteration through the loop.
    * `$loop->depth` = the nesting level of the current loop.
    * `$loop->parent` = when in a nested loop, the parent's loop variable.
* Class and Style directives -> the `@class` directive conditionally compiles a CSS class string. The directive accepts an array of classes where the array key contains the class or classes you wish to add, while the value is a boolean expression. Likewise, the `@style` directive may be used to conditionally add inline CSS styles to an HTML element:

      @php
        $isActive = false;
        $hasError = true;
      @endphp
 
      <span @class([
        'p-4',
        'font-bold' => $isActive,
        'text-gray-500' => ! $isActive,
        'bg-red' => $hasError,
      ])></span>
 
      <span class="p-4 text-gray-500 bg-red"></span>

      --------------------------

      @php
        $isActive = true;
      @endphp
 
      <span @style([
        'background-color: red',
        'font-weight: bold' => $isActive,
      ])></span>
 
      <span style="background-color: red; font-weight: bold;"></span>
* Additional attributes -> these directives will echo their name if the condition inside them evaluates to true:
  * `@checked` directive to easily indicate if a given HTML checkbox input is **checked**.
  * `@selected` directive may be used to indicate if a given select option should be **selected**.
  * `@disabled` directive may be used to indicate if a given element should be **disabled**.
  * `@readonly` directive may be used to indicate if a given element should be **readonly**.
  * `@required` directive may be used to indicate if a given element should be **required**.
* Once directive -> the `@once` directive allows you to define a portion of the template that will only be evaluated once per rendering cycle:
      
       @once
         @push('scripts')
          <script>
            // Your custom JavaScript...
          </script>
         @endpush
       @endonce
* Forms -> anytime you define an HTML form in your application, you should include a hidden CSRF token field in the form so that the CSRF protection middleware can validate the request:

       <form method="POST" action="/profile">
         @csrf
 
         ...
       </form>
  Since HTML forms can't make `PUT`, `PATCH`, or `DELETE `requests, you will need to add a hidden _method field to spoof these HTTP verbs. The `@method` Blade directive can create this field for you:
       
       <form action="/foo/bar" method="POST">
         @method('PUT')
 
         ...
       </form>
  The `@error` directive may be used to quickly check if validation error messages exist for a given attribute. Within an `@error` directive, you may echo the `$message` variable to display the error message:
     
       <!-- /resources/views/post/create.blade.php -->
 
       <label for="title">Post Title</label>
 
       <input id="title" type="text" class="@error('title') is-invalid @else is-valid @enderror">
 
       @error('title')
         <div class="alert alert-danger">{{ $message }}</div>
       @enderror
* Push and PushIf directives -> blade allows you to push to named stacks which can be rendered somewhere else in another view or layout. This can be particularly useful for specifying any JavaScript libraries required by your child views:
 
       @push('scripts')
         <script src="/example.js"></script>
       @endpush
  If you would like to `@push` content if a given boolean expression evaluates to true, you may use the @pushIf directive:

       @pushIf($shouldPush, 'scripts')
         <script src="/example.js"></script>
       @endPushIf
## Blade Layouts
Most web applications maintain the same general layout across various pages. Two distinctions can be made with Blade: **Component Layouts** and **Template Inheritance Layouts**.

### Component Layouts
It's convenient to define a layout as a single Blade component and then use it throughout our application. 

    <!-- resources/views/components/layout.blade.php -->
 
    <html>
      <head>
        <title>{{ $title ?? 'Todo Manager' }}</title>
      </head>
      <body>
        <h1>Todos</h1>
        <hr/>
        {{ $slot }}
      </body>
    </html>
Once the layout component has been defined, we may create a Blade view that utilizes the component:

    <!-- resources/views/tasks.blade.php -->

    <x-layout>
      @foreach ($tasks as $task)
        {{ $task }}
      @endforeach
    </x-layout>

Remember, content that is injected into a component will be supplied to the default `$slot` variable within our layout component. As you may have noticed, our layout also respects a `$title` slot if one is provided; otherwise, a default title is shown. We may inject a custom title from our task list view using the standard slot syntax:

    <!-- resources/views/tasks.blade.php -->
 
    <x-layout>
      <x-slot:title>
        Custom Title
      </x-slot>
 
      @foreach ($tasks as $task)
        {{ $task }}
      @endforeach
    </x-layout>

### Template Inheritance Layouts
Layouts may also be created via "**Template Inheritance**". This was the primary way of building applications prior to the introduction of components. To get started, let's take a look at a simple example:

    <!-- resources/views/layouts/app.blade.php -->
 
    <html>
      <head>
        <title>App Name - @yield('title')</title>
      </head>
      <body>
        @section('sidebar')
          This is the master sidebar.
        @show
 
        <div class="container">
          @yield('content')
        </div>
      </body>
    </html>
Unlike Component Layouts, as you can see, this file contains typical HTML mark-up. The `@section` directive, as the name implies, defines a section of content, while the `@yield` directive is used to display the contents of a given section. The `@endsection` directive will only define a section while `@show` **will define and immediately yield** the section.

When defining a child view, use the `@extends` Blade directive to specify which layout the child view should "inherit". Views which extend a Blade layout may inject content into the layout's sections using `@section` directives. Remember, as seen in the example above, the contents of these sections will be displayed in the layout using `@yield`:

      @extends('layouts.app')
 
      @section('title', 'Page Title')
 
      @section('sidebar')
        @parent
 
        <p>This is appended to the master sidebar.</p>
      @endsection
 
      @section('content')
        <p>This is my body content.</p>
      @endsection
   In this example, the sidebar section is utilizing the `@parent` directive to append (rather than overwriting) content to the layout's sidebar. The `@parent` directive will be replaced by the content of the layout when the view is rendered.
## Localization
Laravel's localization features provide a convenient way to retrieve strings in various languages, allowing you to easily support multiple languages within your application.

Laravel provides two ways to manage translation strings:
* PHP files in subdirectories for each language within the lang directory
* JSON files for each language that are placed within the lang directory

By default, the Laravel application skeleton does not include the lang directory. If you would like to customize Laravel's language files or create your own, you should scaffold the lang directory via the `lang:publish` Artisan command:

    php artisan lang:publish
The default language for your application is stored in the `config/app.php` configuration file's locale configuration option. You are free to modify this value to suit the needs of your application.

You may modify the default language for a single HTTP request at runtime using the setLocale method provided by the `App` facade:

    use Illuminate\Support\Facades\App;
 
    Route::get('/greeting/{locale}', function (string $locale) {
      if (! in_array($locale, ['en', 'es', 'fr'])) {
        abort(400);
      }
 
      App::setLocale($locale);
 
      // ...
    });
You may use the `{{ }}` echo syntax to display the translation string:

    {{ __('messages.welcome') }}

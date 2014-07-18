### Views

You can create your own view in your `app/views` folder and make sure all of views to extends `admin::layouts.master` view. Here's an example.

```html
@extends('admin::layouts.master')

@section('content')

   <h1>Hello there</h1>

@stop
```

In that master page, i include 3 section you can use. That is `style`, `content` and `script`. The `style` section is used to add some custom css, the `content` is used to showing a content and the `script` is used to add some custom script. Here's an example.

```html
@extends('admin::layouts.master')

@section('style')
    <style>h1{ font-size: 24px; }</style>
@stop

@section('content')

   <h1>Hello there</h1>

@stop

@section('script')
    <script> alert("Hello!"); </script>
@stop
```
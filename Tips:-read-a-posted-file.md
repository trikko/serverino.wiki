If file is posted inside request body:

```d
auto file_content = request.body;
```

If file is posted using a form:

```d
assert(request.form("form_field_name").isFile == true);

// This file will be deleted soon, copy or move this file if you want to keep it.
auto file_path = request.form.read("form_field_name").path;     // Ex: /tmp/serverino_upload_23424243243_213123
auto file_name = request.form.read("form_field_name").filename; // Ex: test.zip
```
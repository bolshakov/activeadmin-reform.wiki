ActiveAdmin executes a lot of magic at startup, which is ran pretty much every time you execute a rails or rake command. This can trip you up.

For example, the following will give an error on Codeship: 

In app/admin/forms/industry_form.rb

```
require 'reform'

module Admin
  class IndustryForm < Reform::Form
    property :name
    validates :name, presence: true, length: { maximum: 200 }
  end
end
```

And in app/admin/industry.rb:

```
ActiveAdmin.register Industry do
  form_class Admin::IndustryForm

  form do |f|                                                                                                      
    f.semantic_errors(*f.object.errors.keys)                                                                       
                                                                                                                   
    f.inputs do                                                                                                    
      f.input :name                                                                                                
    end                                                                                                            
                                                                                                                   
    f.actions                                                                                                      
  end                                                                                                              
end
```

When the Codeship CI tries to execute `RAILS_ENV=test rake db:schema:load` it will give the error:

```
rake aborted!
NameError: uninitialized constant Admin::IndustryForm
```

## Solution

The solution is to add:

`require 'forms/industry_form'`

to the top of `app/admin/industry.rb`.

Note the path is `forms/industry_form` which resolves to `app/admin/forms/industry_form`

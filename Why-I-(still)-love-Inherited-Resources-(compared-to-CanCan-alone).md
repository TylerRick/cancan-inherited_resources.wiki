# Helper methods for loading resources, etc. *are defined in the controller*

In CanCan, methods like `load_resource`, `resource_params`, `parent_resource`, `load_collection`, `load_resource_instance` (also `new_actions`, `fetch_parent(name)`) are hidden away in `ControllerResourceLoader`.

While that may satisfy a purist who loves this separation of concerns... _it's not as convenient_ if you ever run into a case where the options they've exposed don't let you customize/configure the behavior in the way you need right now.

In inherited_resources, the helper methods that load resources and such *are defined in the controller*.

As such, even if there isn't a nice DSL for doing something, it's almost *always* possible to configure it in whatever advanced way you need simply by overriding one of their helpers...

For example, I noticed there was no `except` option like there is in CanCan's `load_resource`:

```
load_resource through: :company, find_by: :confirmation_token, except: :confirm
```

so I couldn't just do:

```
    belongs_to :company                                                      
    defaults finder: :find_by_confirmation_token!, except: :confirm
```

but I could always do this to put any logic I want around which method to use for the finder:

```
   def method_for_find                                                           
     if action_name == 'confirm'                                                 
       :find_by_confirmation_token                                               
     else                                                                        
       super                                                                     
     end                                                                         
   end  
```

# CanCan: Can't specify any finder like you can in Inherited Resources

Can only specify a `find_by_...!` finder.

In my example above again, I needed to use a non-`!` finder, `find_by_confirmation_token` instead of `find_by_confirmation_token!` for one of the actions so that I could handle the case where no record was found instead of forcing it to be a 404. No flexibility to do that with CanCan alone.


# CanCan: To customize they want you to define more before actions

leads to before action hell
spaghetti code of excepts and "only"s

# Inherited Resources gets/sets instance variables consistently

In CanCan, you have to remember to do `@thing ||= ` yourself.
(need example)

# The helper names are shorter and easier to remember


CanCan | Inherited Resources
------------ | -------------
`load_resource_instance` | `resource`
`load_collection` | `collection`


# It's more customizable and expressive, generally

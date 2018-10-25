# `defaults`

Class methods like `belongs_to` are reasonable because they have a pretty specific semantic meaning.

But it should not define a class method on your controller with such a generic name as `defaults`. The casual reader has no idea what or whom those defaults are for. Is there a general controller config system in Rails and you can use `defaults` to set default values for it? Unfortunately not. Since it is nothing as general as that, it should be named appropriately — perhaps `inherited_resources_defaults` or `configure_inherited_resources` or just `inherited_resources`.

What if my app already has a `defaults` method or Rails core or another Rails extension decided they would also have a class method named `defaults`?.
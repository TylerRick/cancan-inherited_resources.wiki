# Equivalents to CanCan options

CanCan | Inherited Resources
------------ | -------------
`load_resource find_by: :confirmation_token` | `defaults finder: :find_by_confirmation_token!`<br/>or override `method_for_find`

# Methods

Note: Most of these are internal only in CanCan and can't be accessed from the controller.

CanCan | Inherited Resources
------------ | -------------
`load_resource_instance` (`ControllerResourceLoader`) | `resource`
`load_collection` (`ControllerResourceLoader`) | `collection`
`build_resource` (`ControllerResourceBuilder`) | ``
`assign_attributes` (`ControllerResourceBuilder`) | ``
`find_resource` | `resource`?



# Parent resources

**CanCan**:
```
load_resource :company
load_resource through: :company
```

**Inherited Resources**:
```
belongs_to :house_church
```

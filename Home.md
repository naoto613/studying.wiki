PurchaseItem validations otodoke_hope_ymd with otodoke_hope_ymd invalid day behaves like be invalid is expected to be invalid
     Failure/Error: record.errors.add(attribute, :invalid, options.dup.merge!(value: raw_value))
     
     ArgumentError:
       wrong number of arguments (given 3, expected 1..2)
     Shared Example Group: "be invalid" called from ./spec/models/purchase_item_spec.rb:580
     # ./lib/rails_ext/active_model/validations/date_validator.rb:44:in `rescue in validate_each'
     # ./lib/rails_ext/active_model/validations/date_validator.rb:40:in `validate_each'
     # ./lib/rails_ext/active_model/validations/date_validator.rb:18:in `block in validate'
     # ./lib/rails_ext/active_model/validations/date_validator.rb:16:in `each'
     # ./lib/rails_ext/active_model/validations/date_validator.rb:16:in `validate'
     # ./spec/support/shared_examples.rb:11:in `block (2 levels) in <top (required)>'
     # ./spec/rails_helper.rb:68:in `block (3 levels) in <top (required)>'
     # ./spec/rails_helper.rb:67:in `block (2 levels) in <top (required)>'
     # ------------------
     # --- Caused by: ---
     # Date::Error:
     #   invalid date
     #   ./lib/rails_ext/active_model/validations/date_validator.rb:42:in `initialize'


DEPRECATION WARNING: Initialization autoloaded the constants ActionText::ContentHelper and ActionText::TagHelper.

Being able to do this is deprecated. Autoloading during initialization is going
to be an error condition in future versions of Rails.

Reloading does not reboot the application, and therefore code executed during
initialization does not run again. So, if you reload ActionText::ContentHelper, for example,
the expected changes won't be reflected in that stale Module object.

`config.autoloader` is set to `classic`. These autoloaded constants would have been unloaded if `config.autoloader` had been set to `:zeitwerk`.

In order to autoload safely at boot time, please wrap your code in a reloader
callback this way:

    Rails.application.reloader.to_prepare do
      # Autoload classes and modules needed at boot time here.
    end

That block runs when the application boots, and every time there is a reload.
For historical reasons, it may run twice, so it has to be idempotent.

Check the "Autoloading and Reloading Constants" guide to learn more about how
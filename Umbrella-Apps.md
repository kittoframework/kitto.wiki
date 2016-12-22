In this page you may find information about using Kitto in an umbrella environment.

### Configuration

For Kitto to know that your application is under an umbrella app structure, you have to add the following:

```
config :kitto, otp_app: :name_of_your_app
```
    
Example:
    
For a dashboard generated with `mix kitto.new photos` the value of `:otp_app` must be `:photos`
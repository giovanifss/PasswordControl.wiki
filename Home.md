## Password Security

Every system that need registering users must ensure the security of the passwords of its customers, is always very dangerous to store your passwords as plain text. To avoid these problems, it is strongly recommended to use the hash technique, that in a high-level definition, turns a given input into a byte sequence, this sequence doesn't make any sense to anyone who has access to it. So with this sequence, called "hash", so if anyone has access to this sequence will not get any relevant information. This is only a really high-level explanation.

## So what is Password Control?

Password Control is a security library written in ruby, designed to manipulate hash algorithms at a high level, making possible for anyone with any knowledge in information security handle passwords properly.

## How to use Password Control?

The only things you need to know to use Password Control and secure your passwords are:

#### Securing a password:
```ruby
passControl = PasswordController.new :secret => "The user password"
```

The Password Control will take care to hash this secret with one of the most secure password nowadays: bcrypt.

#### Saving data:
```ruby
passControl.prepareForSave()
```

This function will return an HashMap with all informations needed for future comparisons. Will be something like this:
```ruby
{:secret => "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy", :algorithm => "bcrypt"}
```

#### Restoring from database:

For compare in the future, get the HashMap stored in database and pass as argument to PassControl:
```ruby
passControl = PasswordController.new HASHMAP_IN_DATABASE
```
This HASHMAP_IN_DATABASE will have a content like this:
```ruby
{
:secret => "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy",
:algorithm => "bcrypt"
}
```

#### Comparison:

And for compare the hash with the user password, simple use funcion "=="
```ruby
passControl == "user password"
```

As simple as it sounds!

### More deeply

This library support and abstract the following hash algorithm:
- Scrypt - from gem: https://rubygems.org/gems/scrypt/versions/2.0.2
- Bcrypt - from gem: https://rubygems.org/gems/bcrypt-ruby/versions/3.1.5
- SHA256
- SHA384
- SHA512
- MD5

Features for people who understand a bit more about security:

#### Setting the desired hash algorithm for the library:

If you don't want to use bcrypt to hash the secret, you can specify the desired algorithm:
```ruby
# algorithms: 
# "sha256"
# "sha384"
# "sha512" 
# "scrypt" 
# "bcrypt"
# "md5"
passControl = PasswordController.new :secret => "User password", :algorithm => "Your option here"
```

For example, let's set scrypt as our algorithm:
```ruby
passControl = PasswordController.new :secret => "User password", :algorithm => "scrypt"
```
Now the library will use the scrypt algorithm to hash this secret.

#### Salt:

The password_control gem will take care of strong salt generation for each hashing process, using OpenSSL library from ruby:
```ruby
OpenSSL::Random.random_bytes
```



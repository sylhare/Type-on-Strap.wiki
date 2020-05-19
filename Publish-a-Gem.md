Ok leaving here some more insight. 

### Manually

First to test that the gem gets all the required documents:
```bash
gem build type-on-strap.gemspec 
gem unpack type-on-strap-x.x.gem 
```

Then the part that changed, I have removed that "git" thing because it was trouble some. Instead I start with all of the documents and I select the repository and files I want:

```ruby
spec.files         = Dir.glob("**/{*,.*}").select do |f|
    f.match(%r{^(assets|pages|_(portfolio|includes|layouts|sass)/|(LICENSE|Gemfile|_config.yml|index.html)((\.(txt|md|markdown)|$)))}i)
  end
```

I could have used a `.reject` to remove some files, or a `&` after `end` to add manually a directory/page with `Dir[file, directory/**]`.

No I want to push the gem online and test it from there. 
```bash
# Push the gem online
gem push type-on-strap-x.x.gem 
# Delete the gem online
gem yank type-on-strap -v x-x 
```

### Travis-ci

- [Building a Ruby Project](https://docs.travis-ci.com/user/languages/ruby/)
- [RubyGems Deployment](https://docs.travis-ci.com/user/deployment/rubygems/)
- [Build Stages: Deploying to Rubygems](https://docs.travis-ci.com/user/build-stages/deploy-rubygems/)



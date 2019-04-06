## Install gem
```
$ gem install carrierwave
```
```
gem 'carrierwave', '~> 1.0'
```
## Generate uploader
```
rails generate uploader Picture
```

- Here is the uploader class: 
```
class PictureUploader < CarrierWave::Uploader::Base
  storage :file

 def store_dir
    "uploads/#{model.class.to_s.underscore}/#{mounted_as}/#{model.id}"
  end
end
```

## Update Posts Controller
```
    def post_params
      # params.fetch(:post, {})
      params.require(:post).permit(:message, :picture)
    end
```

## Update Posts.rb
```
require 'carrierwave/orm/activerecord'

class Post < ApplicationRecord
    # attr_accessor :picture
    mount_uploader :picture, PictureUploader
end
```

## Update _form.html.erb
```
<%= form_with(model: post, local: true, :html => {multipart: true}) do |form| %>

<%= form.file_field :picture %>
```

## Display image on the page
```
<%= image_tag @post.picture_url.to_s %>
```

## Create thumbnail

- I was getting an error which stopped RMagick gem installing successfully. I found this: https://github.com/ttscoff/Slogger/issues/344 
- Ran the commands in this order (give or take!)

```
brew remove imagemagick
brew install imagemagick

brew uninstall pkg-config
brew install pkg-config

brew unlink pkg-config && brew link pkg-config
brew remove imagemagick

brew unlink imagemagick
brew install imagemagick@6 && brew link imagemagick@6 --force

gem 'rmagick', '~> 2.15', '>= 2.15.4'

gem install rmagick -v 2.15.4
```

- Update the show.html.erb view with the following: 
```
<%= image_tag @post.picture_url(:thumb).to_s %>
```

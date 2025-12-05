There are various roots in the project. The admin is secure and is tested for on load of the app.

```rb
class ApplicationController < ActionController::Base

# Set meta tags
before_action :set_meta_data

# Ensure the admin layout is used when signed in
layout :layout_by_resource

  

private

# Choose the layout based on whether the admin is signed in or not.
#
# If the admin is signed in, it will use the admin layout.
# Otherwise, it will use the application layout.
def layout_by_resource
	if milk_admin_signed_in?
		"admin"
	else
		"application"
	end
end

  

# app/controllers/application_controller.rb
def set_meta_data
	set_meta_tags site: "https://herokuapp.com/",
				title: "Developer3027 | Mason Roberts",
				reverse: true,
				separator: "|",
				description: "Developing the web with Ruby on Rails. Mason Roberts has built a corner of the internet to showcase what he can do as a designer and developer as well as be both a client hub and learning center.",
				keywords: "Ruby, Rails, RoR, Ruby on Rails, Node, React, Vue, JavaScript, HTML, CSS, Express, PG, PostgreSQL, MongoDB, Mongoose, MERN, MEAN, MERN Stack, Full Stack, Web Development, Web Design, Web Designer, Web Developer, Mason Roberts, Developer 3027",
				canonical: request.original_url,
				noindex: !Rails.env.production?,
				og: {
					title: :title,
					type: "website",
					url: request.original_url,
					image: "https://milk-blog.s3.us-east-2.amazonaws.com/og-image.png",
					image_alt: "Mason Roberts platform",
					site_name: "https://herokuapp.com/"
				}
end

end
```
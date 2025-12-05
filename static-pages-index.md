# App Root - Public
The public app root is a static page called index. It is `views/static_pages/index/html.erb`. The controller includes the index action:

```rb
def index

	@featured_projects = Project.where(featured: true).order(updated_at: :desc).pluck(:short_title, :short_description).map do |title, description|
	{
		title: title,
		description: description,
		path: "/#{title.parameterize}"
	}
end

end
```

The Projects model includes a 'featured' boolean so I can show the featured projects at the bottom of the root.
# Rogue Media Lab - Root

![Home screen for Rogue Media Lab](images/Screenshot%20from%202025-11-09%2008-59-33.png)

The RML home view is set up differently than Rails convention. The project needed to handle separate roots for various sub projects. Featured projects needed to feel like you were stepping from the portfolio, into a new site / app, while never actually leaving the portfolio. This being the case then these roots needed there own separate navigation.

## Header
The main root includes it's header. This is different than some of the others and not evaluated in the layout. It is rendered as a partial but inside a different layout than those of the layout. This helps show the flexibility of Rails and still follows convention. The main nav partial is located in the *shared* folder in views.

## Info Links
Under the header is the information section. The left side is a turbo frame called "*info*". It includes the RML intro image on load. This image can be returned to by clicking the name in the header. The right side bar contains links that drive the turbo frame. These links are generated from a helper in "*app/helpers/sidebar_helper.rb*". This provides that React feel without the overhead. These frames are built on the server side and shipped to the view. These follow Rails convention.

## Featured Projects
This section renders a partial that loops over the featured projects to display them, located in the *shared* folder in views. This follows Rails convention.
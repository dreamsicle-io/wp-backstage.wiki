Create standardized and deployable WordPress objects like post types with meta boxes and custom fields, taxonomy terms with custom fields, options pages with custom fields and widgets with custom fields; and extend existing WordPress objects like pages, posts, attachments, categories, tags, users and nav menu items.

## Getting Started

Setting up backstage is simple. This can be accomplished using a [function](#initialize-using-a-function), or a [class](#initialize-using-a-class). Using a function will offer the fastest set up. Using a class will offer more organization and robust code, but requires a building the class in a seperate file, and including/initializing it in the `functions.php` file. See examples of both below.

### Initialize using a function

Create a function in the `functions.php` file of the theme, and hook it to the `after_setup_theme` hook. _This is the fastest way set up WP Backstage_.

**theme/functions.php**

```php
function wp_backstage_init() {

	// Place backstage configurations here.

}

add_action( 'after_setup_theme', 'wp_backstage_init', 10 );
```

### Initialize using a class

Create a file at `theme/includes/class-theme-wp-backstage.php`, Then require the file and initialize the class on the `after_setup_theme` hook in the `functions.php` file of the theme. _This is the recommended way to set up WP Backstage_.

This method will produce more robust code, and offer better organization and compartmentalization. The nature of class structure also provides access to a constructor that can be used to set up variables that can be reused across configurations (like reading settings, or loading posts/taxonomies and preparing them as options for enumerable fields like selects and radios). This also gives a clean place to attach to the plugin's filters and hooks to do things like modifying the output of a field's column, or hooking the rendering code for a widget or nav menu item.

**theme/includes/class-theme-wp-backstage.php**

```php
class Theme_WP_Backstage {

	public function init() {
		add_action( 'after_setup_theme', array( $this, 'init_options' ), 10 );
		add_action( 'after_setup_theme', array( $this, 'init_users' ), 10 );
		add_action( 'after_setup_theme', array( $this, 'init_post_types' ), 10 );
		add_action( 'after_setup_theme', array( $this, 'init_taxonomies' ), 10 );
		add_action( 'after_setup_theme', array( $this, 'init_nav_menu_items' ), 10 );
		add_action( 'after_setup_theme', array( $this, 'init_widgets' ), 10 );
	}

	public function init_options() {
		// Place the options configurations here.
	}

	public function init_users() {
		// Place the user configurations here.
	}

	public function init_post_types() {
		// Place the post type configurations here.
	}

	public function init_taxonomies() {
		// Place the taxonomy configurations here.
	}

	public function init_nav_menu_items() {
		// Place the nav menu item configurations here.
	}

	public function init_widgets() {
		// Place the widget configurations here.
	}
}
```

Require and initialize the class in the `functions.php` file. It is best practice to check if the plugin is available before requiring and initializing. The simplest and most reliable way to do so is to check if the `WP_Backstage` class exists in scope. Hook the initialization of the class to the `after_setup_theme` hook; but because the class will hook its methods to this hook as well (default is priority `10`), it is also best practice to hook the initialization of the class at priority `0`.

**theme/functions.php**

```php

if ( class_exists( 'WP_Backstage' ) ) {
	require get_template_directory() . '/includes/class-theme-wp-backstage.php';
	add_action( 'after_setup_theme', array( new Theme_WP_Backstage(), 'init' ), 0 );
}
```

### Working Example

See the following example of a working configuration. This example will create a custom post type with a single custom meta box containing a single text field. Ensure to prefix the function with the theme's prefix and replace all text domains with the theme's text domain. Once this is placed, visit "Settings -> Permalinks" in the WordPress admin dashboard and hit "Save" to flush the WordPress rewrite rules.

**theme/functions.php**

```php
function wp_backstage_init() {

	WP_Backstage_Post_Type::add(
		'wp_backstage_post',
		array(
			'menu_name'     => __( 'Test Posts', 'wp_backstage_examples' ),
			'singular_name' => __( 'Test Post', 'wp_backstage_examples' ),
			'plural_name'   => __( 'Test Posts', 'wp_backstage_examples' ),
			'description'   => __( 'This is a test non-hierarchical post type.', 'wp_backstage_examples' ),
			'singular_base' => 'test-post',
			'archive_base'  => 'test-posts',
			'rest_base'     => 'test-posts',
			'taxonomies'    => array( 'category', 'post_tag' ),
			'glance_item'   => true,
			'meta_boxes'    => array(
				array(
					'id'          => 'wp_backstage_post_fields',
					'title'       => __( 'All Fields', 'wp_backstage_examples' ),
					'description' => __( 'These extra meta fields control further details about the test post. <a href="#">Example Link</a>', 'wp_backstage_examples' ),
					'context'     => 'normal',
					'priority'    => 'high',
					'fields'      => array(
						array(
							'type'        => 'text',
							'name'        => 'wp_backstage_text_field',
							'label'       => __( 'Text', 'wp_backstage_examples' ),
							'description' => __( 'Enter some text.', 'wp_backstage_examples' ),
							'has_column'  => true,
							'is_sortable' => true,
						),
					),
				),
			),
		)
	);
}

add_action( 'after_setup_theme', 'wp_backstage_init', 10 );
```

## Declare Theme Support

A theme can declare support for WP Backstage. This provides a place to enable feature flags for the plugin. The first parameter must be set to `wp-backstage` while the second parameter is an array of arguments.

```php
add_theme_support( 'wp-backstage', array() );
```

### Theme Support Arguments

- **tests-enabled** `bool` ― Whether the bundled test configuration is enabled or not.

## Plugin Dependencies

This plugin currently requires that the [Gutenberg Editor](https://wordpress.org/gutenberg) be disabled. To accomplish this in the cleanest possible way, two plugins should be installed.

- [Classic Editor](https://wordpress.org/plugins/classic-editor) by [WordPress Contributors](https://profiles.wordpress.org/wordpressdotorg)
- [Classic Widgets](https://wordpress.org/plugins/classic-widgets) by [WordPress Contributors](https://profiles.wordpress.org/wordpressdotorg)

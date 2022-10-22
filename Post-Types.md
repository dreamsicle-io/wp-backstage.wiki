WP Backstage can create new custom post types with deeply integrated custom fields.

## Arguments

- **menu_name**: `string` ― The post type's menu name as displayed in the admin menu. If omitted, this will default to the `plural_name` argument.
- **singular_name**: `string` ― The post type's singular name.
- **description**: `string` ― The post type's description.
- **singular_base**: `string` ― The singular post type's URL base.
- **archive_base**: `string` ― The post type's archive URL base.
- **rest_base**: `string` ― The post type's REST API endpoint base. If omitted, this post type will be excluded from the REST API.
- **taxonomies**: `array` ― The taxonomies that have a relationship to this post type.
- **glance_item**: `bool` ― Whether this post type should be added to the "At a Glance" dashboard widget or not.
- **activity**: `bool` ― Whether this post type should be added to the "Activity" dashboard widget or not.
- **meta_boxes**: `array` ― An array of meta box arguments.
    - **id**: `string` ― The meta box's ID.
    - **title**: `string` ― The meta box's title.
    - **description**: `string` ― The meta box's description.
    - **context**: `normal|side|advanced` ― The meta box's default context (what meta box section of the post add/edit page this meta box should be added to).
    - **priority**: `high|default|low` ― The meta box's priority (the order of the meta box in context).
    - **fields**: `array` ― The meta box's fields.

## Add

```php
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
        'activity'      => true,
        'meta_boxes'    => array(
            array(
                'id'          => 'wp_backstage_post_fields',
                'title'       => __( 'All Fields', 'wp_backstage_examples' ),
                'description' => __( 'These extra meta fields control further details about the test post. <a href="#">Example Link</a>', 'wp_backstage_examples' ),
                'context'     => 'normal',
                'priority'    => 'high',
                'fields'      => array(),
            ),
            array(
                'id'          => 'wp_backstage_post_extras',
                'title'       => __( 'Extras', 'wp_backstage_examples' ),
                'description' => __( 'These extra meta fields control further details about the test post. <a href="#">Example Link</a>', 'wp_backstage_examples' ),
                'context'     => 'side',
                'priority'    => 'low',
                'hidden'      => true,
                'fields'      => array(),
            ),
        ),
    )
);
```

## Modify

```php
WP_Backstage_Post_Type::modify(
    'post',
    array(
        'meta_boxes' => array(
            array(
                'id'          => 'wp_backstage_default_post_fields',
                'title'       => __( 'All Fields', 'wp_backstage_examples' ),
                'description' => __( 'These extra meta fields control further details about the default post. <a href="#">Example Link</a>', 'wp_backstage_examples' ),
                'context'     => 'normal',
                'priority'    => 'high',
                'fields'      => array(),
            ),
            array(
                'id'          => 'wp_backstage_default_post_extras',
                'title'       => __( 'Extras', 'wp_backstage_examples' ),
                'description' => __( 'These extra meta fields control further details about the default post. <a href="#">Example Link</a>', 'wp_backstage_examples' ),
                'context'     => 'side',
                'priority'    => 'low',
                'hidden'      => true,
                'fields'      => array(),
            ),
        ),
    )
);
```
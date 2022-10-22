WP Backstage can create new custom post types with deeply integrated custom fields.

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
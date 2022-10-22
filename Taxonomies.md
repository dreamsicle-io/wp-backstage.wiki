WP Backstage can create new custom post types with deeply integrated custom fields.

## Add

```php
WP_Backstage_Taxonomy::add(
    'wp_backstage_cat',
    array(
        'singular_name' => __( 'Test Category', 'wp_backstage_examples' ),
        'plural_name'   => __( 'Test Categories', 'wp_backstage_examples' ),
        'description'   => __( 'This is a test hierarchical taxonomy.', 'wp_backstage_examples' ),
        'public'        => true,
        'hierarchical'  => true,
        'with_front'    => false,
        'archive_base'  => 'test-category',
        'rest_base'     => 'test-tag',
        'post_types'    => array( 'wp_backstage_page', 'wp_backstage_post' ),
        'fields'        => array(),
    )
);
```

## Modify

```php
WP_Backstage_Taxonomy::modify(
    'category',
    array(
        'fields' => array(),
    )
);
```
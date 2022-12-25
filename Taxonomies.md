WP Backstage can create new custom post types with deeply integrated custom fields.

## Arguments

- **singular_name** `string` ― The taxonomy's singular name.
- **plural_name** `string` ― The taxonomy's plural name.
- **description** `string` ― The taxonomy's description.
- **public** `bool` ― Whether the taxonomy is public or not.
- **hierarchical** `bool` ― Whether the taxonomy is hierarchical (like categories) or not (like tags).
- **with_front** `bool` ― Whether the taxonomy's archive URL is prefixed with the post permalink front (all static text before the first merge tag) as set in "Settings -> Permalinks".
- **archive_base** `string` ― The taxonomy archive's URL base.
- **rest_base** `string` ― The taxonomy's endpoint in the REST API. If omitted, this will disable the REST API for this taxonomy.
- **post_types** `array` ― The post type names that have a relationship to this taxonomy.
- **fields** `array` ― The taxonomy's fields.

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
        'rest_base'     => 'test-category',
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
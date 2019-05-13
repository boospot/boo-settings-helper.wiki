Fields Array have a number of options that can be configured.

All Fields arrays are sub arrays of main config array under its `fields` array element.

All possible options of field array will look something like this:

```

array(
    'id'                => 'some_unique_id', // string  (Must be unique for one config array
    'label'             => __( 'My Field Label', 'plugin-name' ), // Text
    'desc'              => __( 'Some description of my field', 'plugin-name' ), // Text
    'type'              => '',      // string           (field type name like: 'select', 'radio' , 'media'. Default: 'text')
    'placeholder'       => '',      // string           (Used for fields where placeholder attribute works)
    'default'           => '',      // string | array   (Depending upon the field where used)
    'options'           => array(), // array            (used for: select, radio, multicheck, media)
//  'callback'          => '',      // string | array   (function name to be used to render field )
//  'sanitize_callback' => '',      // string | array   (function name to be used for sanitization )
    'show_in_rest'      => true,    // true | false     ( Default: true )
    'class'             => 'my_custom_css_class',       // separate more classes with space
    'size'              => 'regular',  // 'small' | 'regular' | 'large'  ( Default: 'regular' )
),
```
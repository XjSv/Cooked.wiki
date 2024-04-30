**'cooked_print_content'**  
Customize the "Print Recipe" content.

**Example:**

```php
add_filter( 'cooked_print_content', 'custom_cooked_print_content', 10, 1 );
function custom_cooked_print_content( $content ){
    // Add a copyright notice to the bottom of the print view.
    return $content . wpautop( 'Copyright &copy;2017 Company Name. All Rights Reserved.' );
}
```

**'cooked_fsm_content'**   
Customize the "Full-Screen Mode" content.

**Example:**

```php
add_filter( 'cooked_fsm_content', 'custom_cooked_fsm_content', 10, 1 );
function custom_cooked_fsm_content( $content ){

    // Add a copyright notice under the directions.<br>    $content = '<div class="cooked-fsm-ingredients cooked-fsm-content cooked-active">';
    $content .= '<div class="cooked-panel">';
        $content .= '<h2>' . esc_html__('Ingredients','cooked') . '</h2>';
        $content .= '[cooked-ingredients]';
    $content .= '</div></div>';
    $content .= '<div class="cooked-fsm-directions cooked-fsm-content">';
    $content .= '<div class="cooked-panel">';
        $content .= '<h2>' . esc_html__('Directions','cooked') . '</h2>';
        $content .= '[cooked-directions]';
        // Our custom content:
        $content .= wpautop( 'Copyright &copy;2017 Company Name. All Rights Reserved.' );
    $content .= '</div></div>';<br>
    return $content;

}
```
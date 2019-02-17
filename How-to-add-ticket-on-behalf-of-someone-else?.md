With version `v0.4.1` or higher you can add a ticket on behalf of any registered user the site.

## Step 1: Enable the Author meta box
On the Add New Ticket/Edit Ticket window, on the very top-right, under the top bar, click on the "Screen Options" and make sure that that **Author** box is :ballot_box_with_check: _checked_.
![author-checkbox](https://user-images.githubusercontent.com/4551598/31802098-125fc796-b56e-11e7-83c4-53a6a1a07143.png)

## Step 2: Change ticket author
On the "Author" meta box, choose someone from the Registered users of the site as the _author_ of the ticket.
![add-ticket-on-your-client-behalf](https://user-images.githubusercontent.com/4551598/31802120-2ec14022-b56e-11e7-9d2e-5443939087c9.png)

# Technical Documentation
By default, [only four (4) user roles are allowed](https://github.com/nanodesigns/nanosupport/blob/v0.5.1/includes/ns-cpt-nanosupport.php#L466-L485) in the dropdown list:

1. Administrator (`administrator`)
2. Editor (`editor`)
3. Author (`author`)
4. Support Seeker (`support_seeker`)

If you need other user roles to add to the dropdown list, you can use the NanoSupport Filter hook: `nanosupport_assigned_user_role`.

For example, placing the following code in your theme's `functions.php` will add the Subscriber (`subscriber`) user role on the dropdown list:

```php
<?php
add_filter( 'nanosupport_assigned_user_role', 'mycode_add_subscriber_to_ns_user_dropdown' );

function mycode_add_subscriber_to_ns_user_dropdown($array) {
    $new_array = array(
    	'subscriber' => __('Subscriber')
    );
    $array = array_merge($array, $new_array);

    return $array;
}
```


Once you have installed and activated the [wp-ispconfig3](https://github.com/ole1986/wp-ispconfig3) plugin, the following WooCommerce products shipped with `wc-invoice-pdf` can interact with [ISPConfig3](https://www.ispconfig.org/).

### WC Product Backend

The below screenshot shows the Webspace product shipped with its plugin

![](images/wc-product-webspace.png)

### Order Frontend

WooCommerce Orders with such products allow frontend users to communicate with ISPConfig

![](images/wc-product-frontend-order.png)

### Cart Frontend

Once the frontend user properly enters the required information (E.g. domain part for Webspace product) and placed the order it is marked as recurring invoice.

![](images/wc-product-frontend-cart.png)

### WC Order Backend (Invoice metabox)

The invoice metabox (accessible through WooCommerce Order backend) shows the payment interval and the recipent address for the scheduler.

![](images/wc-order-invoicebox.png)

### Settings

Please make sure the related settings are properly configured for the scheduler.

![](images/wc-invoice-pdf-settings-scheduler.png)
Main part is to set up the modules in the backend:<br>
**dse_products_**

Changelanguage generates the products for other languages by searching the similar SKU:<br>
https://github.com/361GRAD/dse-product-catalog/blob/master/src/Resources/contao/config/config.php#L38
https://github.com/361GRAD/dse-product-catalog/blob/master/src/EventListener/ChangelanguageNavigationListener.php#L10

Products are categorized, also that we get a distinction for the languages (DE, EN, FR):<br>
https://github.com/361GRAD/dse-product-catalog/blob/master/src/Model/DseProductsSetModel.php

**Products**:<br>
The class provides methods for the products:<br>
https://github.com/361GRAD/dse-product-catalog/blob/master/src/Model/DseProductsModel.php

The products have different attributes depending on the subpallet:<br>
https://github.com/361GRAD/dse-product-catalog/blob/master/src/Resources/contao/dca/tl_dse_products.php#L110-L127

Modules to display the products:<br>
https://github.com/361GRAD/dse-product-catalog/tree/master/src/Module

To generate the products for the search index this class will be used:<br>
https://github.com/361GRAD/dse-product-catalog/blob/master/src/Resources/contao/config/config.php#L33
https://github.com/361GRAD/dse-product-catalog/blob/master/src/EventListener/SearchIndexListener.php

**Export**:<br>
Products data will be exported to a CSV File:<br>
https://github.com/361GRAD/dse-product-catalog/blob/master/src/Model/DseProductsExport.php
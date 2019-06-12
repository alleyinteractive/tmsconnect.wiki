## Guide Terms & WordPress Taxonomies

TMS Connect allows you to **map** TMS Guide Terms to custom taxonomies. This allows you to query for objects and setup term archives based on an object's "category".

Guide Terms are configured under the **TMS Objects > Set Guide Terms** menu.

In the following example, assuming your TMS system defined Guide Term CN values, and assuming your theme defined custom taxonomies for "geography" and "period", you could map them like so:

![](https://user-images.githubusercontent.com/329077/59394135-d9e8a480-8d3b-11e9-93f7-7884e5a11862.png)

During the post-processing synchronization step, TMS Connect will automatically create/assign a *term* to each object based on the relationship defined in TMS.

In the previous example, you could then visit a page like `https://www.yoursite.com/my_custom_geography/asia/` to see an archive of all objects that are categorized under Asia as defined in TMS.
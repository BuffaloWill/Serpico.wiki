It is possible to use any XML file at report generation. This is useful, for exemple, to turn XML files produced by tools into appendices.

# Use case exemple

Let's say you used recon-ng to export an xml file, like this :

![image](https://user-images.githubusercontent.com/3451172/39624310-249e68ac-4f99-11e8-86f8-248013195a3c.png)

You can now upload it to Serpico as an appendice

![image](https://user-images.githubusercontent.com/3451172/39624344-418623e2-4f99-11e8-95e0-cf7ea5f71272.png)

And use it in your template

![image](https://user-images.githubusercontent.com/3451172/39624485-bb2efd68-4f99-11e8-8b47-c0b370bf610c.png)

Results:

![image](https://user-images.githubusercontent.com/3451172/40302091-55303510-5cee-11e8-808f-6ac9bf37bd22.png)

This can be done for any tool that export its output in xml format, although it would be easy to extent this capability for file in json, csv, and such.

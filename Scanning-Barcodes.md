## Barcodes and DVDs

DVD Pila! can create DVDs from a barcode that is sent to **/barcode.json**.  The barcode number is looked up on [Yoopsie](http://yoopsie.com/) and additional information is then gathered from [Duck Duck Go](https://duckduckgo.com/).

At least the information is attempted to be gathered.  Some info just isn't out there, or it's too generic for this simple app to identify.

## Configure Your Server

Once you've installed [BarcodePOST](https://play.google.com/store/apps/details?id=com.thehoick.barcodepost&hl=en), or let's face it another app that can scan a barcode then send it via HTTP POST to your DVD Pila! **/barcode.json** URL, configure the app to POST to your DVD Pila! server.

Click the *menu* icon in the upper right hand corner, then click **Servers** in the drop down menu.  Click the **New Server** button and fill in your DVD Pila! installation details:

![](https://raw.githubusercontent.com/asommer70/dvdpila/gh-pages/assets/images/BarcodePOST_screenshots/add_server.png)

Once you've added a **Server Name** and **Server URL** click the **Add Server** button.

## Scanning

Scan a barcode by clicking the **Scan** button:

![](https://raw.githubusercontent.com/asommer70/dvdpila/gh-pages/assets/images/BarcodePOST_screenshots/home_screen.png)

Hold the DVD's barcode in the camera window until the **red** bar goes **green**:

![](https://raw.githubusercontent.com/asommer70/dvdpila/gh-pages/assets/images/BarcodePOST_screenshots/scan.png)

## Post It

If all goes well the DVD cover will show up in BarcodePOST and you can send the barcode to DVD Pila! by clicking the **POST Barcode** button:

![](https://raw.githubusercontent.com/asommer70/dvdpila/gh-pages/assets/images/BarcodePOST_screenshots/post_barcode.png)

Will all of that done you should see your new DVD listed in DVD Pila!.

## Barcodes FTW!

Scanning barcodes for my 800+ DVD collection saved a mountain of time during my archival project.  There are quite a lot of entries that don't have a **file_url** attribute yet, but as I watch them I update them... cause you know the whole watching thing wouldn't work without the **file_url**.
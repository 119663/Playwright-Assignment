# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> View product details
- Location: tests/ui/products.spec.ts:23:5

# Error details

```
Error: expect(page).toHaveTitle(expected) failed

Expected: "Automation Exercise - Product Details"
Received: "Automation Exercise - All Products"
Timeout:  5000ms

Call log:
  - Expect "toHaveTitle" with timeout 5000ms
    14 × unexpected value "Automation Exercise - All Products"

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - banner [ref=e2]:
    - generic [ref=e5]:
      - link [ref=e8] [cursor=pointer]:
        - /url: /
        - img [ref=e9]
      - list [ref=e12]:
        - listitem [ref=e13]:
          - link [ref=e14] [cursor=pointer]:
            - /url: /
            - generic [ref=e15]: 
            - text: Home
        - listitem [ref=e16]:
          - link [ref=e17] [cursor=pointer]:
            - /url: /products
            - generic [ref=e18]: 
            - text: Products
        - listitem [ref=e19]:
          - link [ref=e20] [cursor=pointer]:
            - /url: /view_cart
            - generic [ref=e21]: 
            - text: Cart
        - listitem [ref=e22]:
          - link [ref=e23] [cursor=pointer]:
            - /url: /login
            - generic [ref=e24]: 
            - text: Signup / Login
        - listitem [ref=e25]:
          - link [ref=e26] [cursor=pointer]:
            - /url: /test_cases
            - generic [ref=e27]: 
            - text: Test Cases
        - listitem [ref=e28]:
          - link [ref=e29] [cursor=pointer]:
            - /url: /api_list
            - generic [ref=e30]: 
            - text: API Testing
        - listitem [ref=e31]:
          - link [ref=e32] [cursor=pointer]:
            - /url: https://www.youtube.com/c/AutomationExercise
            - generic [ref=e33]: 
            - text: Video Tutorials
        - listitem [ref=e34]:
          - link [ref=e35] [cursor=pointer]:
            - /url: /contact_us
            - generic [ref=e36]: 
            - text: Contact us
  - generic [ref=e38]:
    - img [ref=e39]
    - textbox [ref=e40]:
      - /placeholder: Search Product
    - button [ref=e41] [cursor=pointer]:
      - generic [ref=e42]: 
  - generic [ref=e45]:
    - generic [ref=e47]:
      - heading [level=2] [ref=e48]: Category
      - generic [ref=e49]:
        - heading [level=4] [ref=e52]:
          - link [ref=e53] [cursor=pointer]:
            - /url: "#Women"
            - generic [ref=e55]: 
            - text: Women
        - heading [level=4] [ref=e58]:
          - link [ref=e59] [cursor=pointer]:
            - /url: "#Men"
            - generic [ref=e61]: 
            - text: Men
        - heading [level=4] [ref=e64]:
          - link [ref=e65] [cursor=pointer]:
            - /url: "#Kids"
            - generic [ref=e67]: 
            - text: Kids
      - insertion [ref=e69]:
        - generic [ref=e72]:
          - heading [level=2] [ref=e74]: Discover more
          - link [ref=e75] [cursor=pointer]:
            - generic [ref=e76]: Frozen Tops For Kids
            - img [ref=e78]
          - link [ref=e80] [cursor=pointer]:
            - generic [ref=e81]: Little Girls Mr. Panda Shirt
            - img [ref=e83]
          - link [ref=e85] [cursor=pointer]:
            - generic [ref=e86]: Kids' Dresses
            - img [ref=e88]
          - link [ref=e90] [cursor=pointer]:
            - generic [ref=e91]: Sleeveless Unicorn Patch Gown - Pink
            - img [ref=e93]
          - link [ref=e95] [cursor=pointer]:
            - generic [ref=e96]: Automation Practice Website
            - img [ref=e98]
          - link [ref=e100] [cursor=pointer]:
            - generic [ref=e101]: API testing
            - img [ref=e103]
          - link [ref=e105] [cursor=pointer]:
            - generic [ref=e106]: Men's Jeans
            - img [ref=e108]
          - link [ref=e110] [cursor=pointer]:
            - generic [ref=e111]: Cotton Mull Embroidered Dress
            - img [ref=e113]
      - generic [ref=e115]:
        - heading [level=2] [ref=e116]: Brands
        - list [ref=e118]:
          - listitem [ref=e119]:
            - link [ref=e120] [cursor=pointer]:
              - /url: /brand_products/Polo
              - generic [ref=e121]: (6)
              - text: Polo
          - listitem [ref=e122]:
            - link [ref=e123] [cursor=pointer]:
              - /url: /brand_products/H&M
              - generic [ref=e124]: (5)
              - text: H&M
          - listitem [ref=e125]:
            - link [ref=e126] [cursor=pointer]:
              - /url: /brand_products/Madame
              - generic [ref=e127]: (5)
              - text: Madame
          - listitem [ref=e128]:
            - link [ref=e129] [cursor=pointer]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e130]: (3)
              - text: Mast & Harbour
          - listitem [ref=e131]:
            - link [ref=e132] [cursor=pointer]:
              - /url: /brand_products/Babyhug
              - generic [ref=e133]: (4)
              - text: Babyhug
          - listitem [ref=e134]:
            - link [ref=e135] [cursor=pointer]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e136]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e137]:
            - link [ref=e138] [cursor=pointer]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e139]: (3)
              - text: Kookie Kids
          - listitem [ref=e140]:
            - link [ref=e141] [cursor=pointer]:
              - /url: /brand_products/Biba
              - generic [ref=e142]: (5)
              - text: Biba
    - generic [ref=e144]:
      - heading [level=2] [ref=e145]: All Products
      - generic [ref=e147]:
        - generic [ref=e148]:
          - generic [ref=e149]:
            - img [ref=e150]
            - heading [level=2] [ref=e151]: Rs. 500
            - paragraph [ref=e152]:
              - link [ref=e153] [cursor=pointer]:
                - /url: "#"
                - img [ref=e154]
                - text: Blue Top
            - generic [ref=e156] [cursor=pointer]:
              - generic [ref=e157]: 
              - text: Add to cart
          - generic [ref=e158]:
            - heading [level=2] [ref=e159]: Rs. 500
            - paragraph [ref=e160]: Blue Top
            - generic [ref=e161] [cursor=pointer]:
              - generic [ref=e162]: 
              - text: Add to cart
        - list [ref=e164]:
          - listitem [ref=e165]:
            - link [ref=e166] [cursor=pointer]:
              - /url: /product_details/1
              - generic [ref=e167]: 
              - text: View Product
      - generic [ref=e169]:
        - generic [ref=e170]:
          - generic [ref=e171]:
            - img [ref=e172]
            - heading [level=2] [ref=e173]: Rs. 400
            - paragraph [ref=e174]:
              - link [ref=e175] [cursor=pointer]:
                - /url: "#"
                - img [ref=e176]
                - text: Men Tshirt
              - link [ref=e178] [cursor=pointer]:
                - img [ref=e180]
                - text: Men's T-shirts
            - generic [ref=e182] [cursor=pointer]:
              - generic [ref=e183]: 
              - text: Add to cart
          - generic [ref=e184]:
            - heading [level=2] [ref=e185]: Rs. 400
            - paragraph [ref=e186]: Men Tshirt
            - generic [ref=e187] [cursor=pointer]:
              - generic [ref=e188]: 
              - text: Add to cart
        - list [ref=e190]:
          - listitem [ref=e191]:
            - link [ref=e192] [cursor=pointer]:
              - /url: /product_details/2
              - generic [ref=e193]: 
              - text: View Product
      - generic [ref=e195]:
        - generic [ref=e196]:
          - generic [ref=e197]:
            - img [ref=e198]
            - heading [level=2] [ref=e199]: Rs. 1000
            - paragraph [ref=e200]:
              - link [ref=e201] [cursor=pointer]:
                - /url: "#"
                - img [ref=e202]
                - text: Sleeveless Dress
            - generic [ref=e204] [cursor=pointer]:
              - generic [ref=e205]: 
              - text: Add to cart
          - generic [ref=e206]:
            - heading [level=2] [ref=e207]: Rs. 1000
            - paragraph [ref=e208]: Sleeveless Dress
            - generic [ref=e209] [cursor=pointer]:
              - generic [ref=e210]: 
              - text: Add to cart
        - list [ref=e212]:
          - listitem [ref=e213]:
            - link [ref=e214] [cursor=pointer]:
              - /url: /product_details/3
              - generic [ref=e215]: 
              - text: View Product
      - generic [ref=e217]:
        - generic [ref=e218]:
          - generic [ref=e219]:
            - img [ref=e220]
            - heading [level=2] [ref=e221]: Rs. 1500
            - paragraph [ref=e222]:
              - text: Stylish Dress
              - link [ref=e223] [cursor=pointer]:
                - img [ref=e225]
                - text: Women's Clothing
            - generic [ref=e227] [cursor=pointer]:
              - generic [ref=e228]: 
              - text: Add to cart
          - generic [ref=e229]:
            - heading [level=2] [ref=e230]: Rs. 1500
            - paragraph [ref=e231]: Stylish Dress
            - generic [ref=e232] [cursor=pointer]:
              - generic [ref=e233]: 
              - text: Add to cart
        - list [ref=e235]:
          - listitem [ref=e236]:
            - link [ref=e237] [cursor=pointer]:
              - /url: /product_details/4
              - generic [ref=e238]: 
              - text: View Product
      - generic [ref=e240]:
        - generic [ref=e241]:
          - generic [ref=e242]:
            - img [ref=e243]
            - heading [level=2] [ref=e244]: Rs. 600
            - paragraph [ref=e245]: Winter Top
            - generic [ref=e246] [cursor=pointer]:
              - generic [ref=e247]: 
              - text: Add to cart
          - generic [ref=e248]:
            - heading [level=2] [ref=e249]: Rs. 600
            - paragraph [ref=e250]: Winter Top
            - generic [ref=e251] [cursor=pointer]:
              - generic [ref=e252]: 
              - text: Add to cart
        - list [ref=e254]:
          - listitem [ref=e255]:
            - link [ref=e256] [cursor=pointer]:
              - /url: /product_details/5
              - generic [ref=e257]: 
              - text: View Product
      - generic [ref=e259]:
        - generic [ref=e260]:
          - generic [ref=e261]:
            - img [ref=e262]
            - heading [level=2] [ref=e263]: Rs. 400
            - paragraph [ref=e264]: Summer White Top
            - generic [ref=e265] [cursor=pointer]:
              - generic [ref=e266]: 
              - text: Add to cart
          - generic [ref=e267]:
            - heading [level=2] [ref=e268]: Rs. 400
            - paragraph [ref=e269]: Summer White Top
            - generic [ref=e270] [cursor=pointer]:
              - generic [ref=e271]: 
              - text: Add to cart
        - list [ref=e273]:
          - listitem [ref=e274]:
            - link [ref=e275] [cursor=pointer]:
              - /url: /product_details/6
              - generic [ref=e276]: 
              - text: View Product
      - generic [ref=e278]:
        - generic [ref=e279]:
          - generic [ref=e280]:
            - img [ref=e281]
            - heading [level=2] [ref=e282]: Rs. 1000
            - paragraph [ref=e283]: Madame Top For Women
            - generic [ref=e284] [cursor=pointer]:
              - generic [ref=e285]: 
              - text: Add to cart
          - generic [ref=e286]:
            - heading [level=2] [ref=e287]: Rs. 1000
            - paragraph [ref=e288]: Madame Top For Women
            - generic [ref=e289] [cursor=pointer]:
              - generic [ref=e290]: 
              - text: Add to cart
        - list [ref=e292]:
          - listitem [ref=e293]:
            - link [ref=e294] [cursor=pointer]:
              - /url: /product_details/7
              - generic [ref=e295]: 
              - text: View Product
      - generic [ref=e297]:
        - generic [ref=e298]:
          - generic [ref=e299]:
            - img [ref=e300]
            - heading [level=2] [ref=e301]: Rs. 700
            - paragraph [ref=e302]: Fancy Green Top
            - generic [ref=e303] [cursor=pointer]:
              - generic [ref=e304]: 
              - text: Add to cart
          - generic [ref=e305]:
            - heading [level=2] [ref=e306]: Rs. 700
            - paragraph [ref=e307]: Fancy Green Top
            - generic [ref=e308] [cursor=pointer]:
              - generic [ref=e309]: 
              - text: Add to cart
        - list [ref=e311]:
          - listitem [ref=e312]:
            - link [ref=e313] [cursor=pointer]:
              - /url: /product_details/8
              - generic [ref=e314]: 
              - text: View Product
      - generic [ref=e316]:
        - generic [ref=e317]:
          - generic [ref=e318]:
            - img [ref=e319]
            - heading [level=2] [ref=e320]: Rs. 499
            - paragraph [ref=e321]: Sleeves Printed Top - White
            - generic [ref=e322] [cursor=pointer]:
              - generic [ref=e323]: 
              - text: Add to cart
          - generic [ref=e324]:
            - heading [level=2] [ref=e325]: Rs. 499
            - paragraph [ref=e326]: Sleeves Printed Top - White
            - generic [ref=e327] [cursor=pointer]:
              - generic [ref=e328]: 
              - text: Add to cart
        - list [ref=e330]:
          - listitem [ref=e331]:
            - link [ref=e332] [cursor=pointer]:
              - /url: /product_details/11
              - generic [ref=e333]: 
              - text: View Product
      - generic [ref=e335]:
        - generic [ref=e336]:
          - generic [ref=e337]:
            - img [ref=e338]
            - heading [level=2] [ref=e339]: Rs. 359
            - paragraph [ref=e340]:
              - text: Half Sleeves Top Schiffli Detailing - Pink
              - link [ref=e341] [cursor=pointer]:
                - img [ref=e343]
                - text: Sleeved Tops
            - generic [ref=e345] [cursor=pointer]:
              - generic [ref=e346]: 
              - text: Add to cart
          - generic [ref=e347]:
            - heading [level=2] [ref=e348]: Rs. 359
            - paragraph [ref=e349]: Half Sleeves Top Schiffli Detailing - Pink
            - generic [ref=e350] [cursor=pointer]:
              - generic [ref=e351]: 
              - text: Add to cart
        - list [ref=e353]:
          - listitem [ref=e354]:
            - link [ref=e355] [cursor=pointer]:
              - /url: /product_details/12
              - generic [ref=e356]: 
              - text: View Product
      - generic [ref=e358]:
        - generic [ref=e359]:
          - generic [ref=e360]:
            - img [ref=e361]
            - heading [level=2] [ref=e362]: Rs. 278
            - paragraph [ref=e363]: Frozen Tops For Kids
            - generic [ref=e364] [cursor=pointer]:
              - generic [ref=e365]: 
              - text: Add to cart
          - generic [ref=e366]:
            - heading [level=2] [ref=e367]: Rs. 278
            - paragraph [ref=e368]: Frozen Tops For Kids
            - generic [ref=e369] [cursor=pointer]:
              - generic [ref=e370]: 
              - text: Add to cart
        - list [ref=e372]:
          - listitem [ref=e373]:
            - link [ref=e374] [cursor=pointer]:
              - /url: /product_details/13
              - generic [ref=e375]: 
              - text: View Product
      - generic [ref=e377]:
        - generic [ref=e378]:
          - generic [ref=e379]:
            - img [ref=e380]
            - heading [level=2] [ref=e381]: Rs. 679
            - paragraph [ref=e382]: Full Sleeves Top Cherry - Pink
            - generic [ref=e383] [cursor=pointer]:
              - generic [ref=e384]: 
              - text: Add to cart
          - generic [ref=e385]:
            - heading [level=2] [ref=e386]: Rs. 679
            - paragraph [ref=e387]: Full Sleeves Top Cherry - Pink
            - generic [ref=e388] [cursor=pointer]:
              - generic [ref=e389]: 
              - text: Add to cart
        - list [ref=e391]:
          - listitem [ref=e392]:
            - link [ref=e393] [cursor=pointer]:
              - /url: /product_details/14
              - generic [ref=e394]: 
              - text: View Product
      - generic [ref=e396]:
        - generic [ref=e397]:
          - generic [ref=e398]:
            - img [ref=e399]
            - heading [level=2] [ref=e400]: Rs. 315
            - paragraph [ref=e401]: Printed Off Shoulder Top - White
            - generic [ref=e402] [cursor=pointer]:
              - generic [ref=e403]: 
              - text: Add to cart
          - generic [ref=e404]:
            - heading [level=2] [ref=e405]: Rs. 315
            - paragraph [ref=e406]: Printed Off Shoulder Top - White
            - generic [ref=e407] [cursor=pointer]:
              - generic [ref=e408]: 
              - text: Add to cart
        - list [ref=e410]:
          - listitem [ref=e411]:
            - link [ref=e412] [cursor=pointer]:
              - /url: /product_details/15
              - generic [ref=e413]: 
              - text: View Product
      - generic [ref=e415]:
        - generic [ref=e416]:
          - generic [ref=e417]:
            - img [ref=e418]
            - heading [level=2] [ref=e419]: Rs. 478
            - paragraph [ref=e420]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e421] [cursor=pointer]:
              - generic [ref=e422]: 
              - text: Add to cart
          - generic [ref=e423]:
            - heading [level=2] [ref=e424]: Rs. 478
            - paragraph [ref=e425]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e426] [cursor=pointer]:
              - generic [ref=e427]: 
              - text: Add to cart
        - list [ref=e429]:
          - listitem [ref=e430]:
            - link [ref=e431] [cursor=pointer]:
              - /url: /product_details/16
              - generic [ref=e432]: 
              - text: View Product
      - generic [ref=e434]:
        - generic [ref=e435]:
          - generic [ref=e436]:
            - img [ref=e437]
            - heading [level=2] [ref=e438]: Rs. 1200
            - paragraph [ref=e439]:
              - text: Little Girls Mr. Panda Shirt
              - link [ref=e440] [cursor=pointer]:
                - img [ref=e442]
                - text: Girl's Shirts
            - generic [ref=e444] [cursor=pointer]:
              - generic [ref=e445]: 
              - text: Add to cart
          - generic [ref=e446]:
            - heading [level=2] [ref=e447]: Rs. 1200
            - paragraph [ref=e448]: Little Girls Mr. Panda Shirt
            - generic [ref=e449] [cursor=pointer]:
              - generic [ref=e450]: 
              - text: Add to cart
        - list [ref=e452]:
          - listitem [ref=e453]:
            - link [ref=e454] [cursor=pointer]:
              - /url: /product_details/18
              - generic [ref=e455]: 
              - text: View Product
      - generic [ref=e457]:
        - generic [ref=e458]:
          - generic [ref=e459]:
            - img [ref=e460]
            - heading [level=2] [ref=e461]: Rs. 1050
            - paragraph [ref=e462]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e463] [cursor=pointer]:
              - generic [ref=e464]: 
              - text: Add to cart
          - generic [ref=e465]:
            - heading [level=2] [ref=e466]: Rs. 1050
            - paragraph [ref=e467]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e468] [cursor=pointer]:
              - generic [ref=e469]: 
              - text: Add to cart
        - list [ref=e471]:
          - listitem [ref=e472]:
            - link [ref=e473] [cursor=pointer]:
              - /url: /product_details/19
              - generic [ref=e474]: 
              - text: View Product
      - generic [ref=e476]:
        - generic [ref=e477]:
          - generic [ref=e478]:
            - img [ref=e479]
            - heading [level=2] [ref=e480]: Rs. 1190
            - paragraph [ref=e481]: Cotton Mull Embroidered Dress
            - generic [ref=e482] [cursor=pointer]:
              - generic [ref=e483]: 
              - text: Add to cart
          - generic [ref=e484]:
            - heading [level=2] [ref=e485]: Rs. 1190
            - paragraph [ref=e486]: Cotton Mull Embroidered Dress
            - generic [ref=e487] [cursor=pointer]:
              - generic [ref=e488]: 
              - text: Add to cart
        - list [ref=e490]:
          - listitem [ref=e491]:
            - link [ref=e492] [cursor=pointer]:
              - /url: /product_details/20
              - generic [ref=e493]: 
              - text: View Product
      - generic [ref=e495]:
        - generic [ref=e496]:
          - generic [ref=e497]:
            - img [ref=e498]
            - heading [level=2] [ref=e499]: Rs. 1530
            - paragraph [ref=e500]: Blue Cotton Indie Mickey Dress
            - generic [ref=e501] [cursor=pointer]:
              - generic [ref=e502]: 
              - text: Add to cart
          - generic [ref=e503]:
            - heading [level=2] [ref=e504]: Rs. 1530
            - paragraph [ref=e505]: Blue Cotton Indie Mickey Dress
            - generic [ref=e506] [cursor=pointer]:
              - generic [ref=e507]: 
              - text: Add to cart
        - list [ref=e509]:
          - listitem [ref=e510]:
            - link [ref=e511] [cursor=pointer]:
              - /url: /product_details/21
              - generic [ref=e512]: 
              - text: View Product
      - generic [ref=e514]:
        - generic [ref=e515]:
          - generic [ref=e516]:
            - img [ref=e517]
            - heading [level=2] [ref=e518]: Rs. 1600
            - paragraph [ref=e519]:
              - text: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - link [ref=e520] [cursor=pointer]:
                - img [ref=e522]
                - text: Women's Clothing
            - generic [ref=e524] [cursor=pointer]:
              - generic [ref=e525]: 
              - text: Add to cart
          - generic [ref=e526]:
            - heading [level=2] [ref=e527]: Rs. 1600
            - paragraph [ref=e528]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e529] [cursor=pointer]:
              - generic [ref=e530]: 
              - text: Add to cart
        - list [ref=e532]:
          - listitem [ref=e533]:
            - link [ref=e534] [cursor=pointer]:
              - /url: /product_details/22
              - generic [ref=e535]: 
              - text: View Product
      - generic [ref=e537]:
        - generic [ref=e538]:
          - generic [ref=e539]:
            - img [ref=e540]
            - heading [level=2] [ref=e541]: Rs. 1100
            - paragraph [ref=e542]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e543] [cursor=pointer]:
              - generic [ref=e544]: 
              - text: Add to cart
          - generic [ref=e545]:
            - heading [level=2] [ref=e546]: Rs. 1100
            - paragraph [ref=e547]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e548] [cursor=pointer]:
              - generic [ref=e549]: 
              - text: Add to cart
        - list [ref=e551]:
          - listitem [ref=e552]:
            - link [ref=e553] [cursor=pointer]:
              - /url: /product_details/23
              - generic [ref=e554]: 
              - text: View Product
      - generic [ref=e556]:
        - generic [ref=e557]:
          - generic [ref=e558]:
            - img [ref=e559]
            - heading [level=2] [ref=e560]: Rs. 849
            - paragraph [ref=e561]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e562] [cursor=pointer]:
              - generic [ref=e563]: 
              - text: Add to cart
          - generic [ref=e564]:
            - heading [level=2] [ref=e565]: Rs. 849
            - paragraph [ref=e566]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e567] [cursor=pointer]:
              - generic [ref=e568]: 
              - text: Add to cart
        - list [ref=e570]:
          - listitem [ref=e571]:
            - link [ref=e572] [cursor=pointer]:
              - /url: /product_details/24
              - generic [ref=e573]: 
              - text: View Product
      - generic [ref=e575]:
        - generic [ref=e576]:
          - generic [ref=e577]:
            - img [ref=e578]
            - heading [level=2] [ref=e579]: Rs. 1299
            - paragraph [ref=e580]:
              - text: Pure Cotton V-Neck T-Shirt
              - link [ref=e581] [cursor=pointer]:
                - img [ref=e583]
                - text: Men's T-shirts
            - generic [ref=e585] [cursor=pointer]:
              - generic [ref=e586]: 
              - text: Add to cart
          - generic [ref=e587]:
            - heading [level=2] [ref=e588]: Rs. 1299
            - paragraph [ref=e589]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e590] [cursor=pointer]:
              - generic [ref=e591]: 
              - text: Add to cart
        - list [ref=e593]:
          - listitem [ref=e594]:
            - link [ref=e595] [cursor=pointer]:
              - /url: /product_details/28
              - generic [ref=e596]: 
              - text: View Product
      - generic [ref=e598]:
        - generic [ref=e599]:
          - generic [ref=e600]:
            - img [ref=e601]
            - heading [level=2] [ref=e602]: Rs. 1000
            - paragraph [ref=e603]: Green Side Placket Detail T-Shirt
            - generic [ref=e604] [cursor=pointer]:
              - generic [ref=e605]: 
              - text: Add to cart
          - generic [ref=e606]:
            - heading [level=2] [ref=e607]: Rs. 1000
            - paragraph [ref=e608]: Green Side Placket Detail T-Shirt
            - generic [ref=e609] [cursor=pointer]:
              - generic [ref=e610]: 
              - text: Add to cart
        - list [ref=e612]:
          - listitem [ref=e613]:
            - link [ref=e614] [cursor=pointer]:
              - /url: /product_details/29
              - generic [ref=e615]: 
              - text: View Product
      - generic [ref=e617]:
        - generic [ref=e618]:
          - generic [ref=e619]:
            - img [ref=e620]
            - heading [level=2] [ref=e621]: Rs. 1500
            - paragraph [ref=e622]: Premium Polo T-Shirts
            - generic [ref=e623] [cursor=pointer]:
              - generic [ref=e624]: 
              - text: Add to cart
          - generic [ref=e625]:
            - heading [level=2] [ref=e626]: Rs. 1500
            - paragraph [ref=e627]: Premium Polo T-Shirts
            - generic [ref=e628] [cursor=pointer]:
              - generic [ref=e629]: 
              - text: Add to cart
        - list [ref=e631]:
          - listitem [ref=e632]:
            - link [ref=e633] [cursor=pointer]:
              - /url: /product_details/30
              - generic [ref=e634]: 
              - text: View Product
      - generic [ref=e636]:
        - generic [ref=e637]:
          - generic [ref=e638]:
            - img [ref=e639]
            - heading [level=2] [ref=e640]: Rs. 850
            - paragraph [ref=e641]: Pure Cotton Neon Green Tshirt
            - generic [ref=e642] [cursor=pointer]:
              - generic [ref=e643]: 
              - text: Add to cart
          - generic [ref=e644]:
            - heading [level=2] [ref=e645]: Rs. 850
            - paragraph [ref=e646]: Pure Cotton Neon Green Tshirt
            - generic [ref=e647] [cursor=pointer]:
              - generic [ref=e648]: 
              - text: Add to cart
        - list [ref=e650]:
          - listitem [ref=e651]:
            - link [ref=e652] [cursor=pointer]:
              - /url: /product_details/31
              - generic [ref=e653]: 
              - text: View Product
      - generic [ref=e655]:
        - generic [ref=e656]:
          - generic [ref=e657]:
            - img [ref=e658]
            - heading [level=2] [ref=e659]: Rs. 799
            - paragraph [ref=e660]: Soft Stretch Jeans
            - generic [ref=e661] [cursor=pointer]:
              - generic [ref=e662]: 
              - text: Add to cart
          - generic [ref=e663]:
            - heading [level=2] [ref=e664]: Rs. 799
            - paragraph [ref=e665]: Soft Stretch Jeans
            - generic [ref=e666] [cursor=pointer]:
              - generic [ref=e667]: 
              - text: Add to cart
        - list [ref=e669]:
          - listitem [ref=e670]:
            - link [ref=e671] [cursor=pointer]:
              - /url: /product_details/33
              - generic [ref=e672]: 
              - text: View Product
      - generic [ref=e674]:
        - generic [ref=e675]:
          - generic [ref=e676]:
            - img [ref=e677]
            - heading [level=2] [ref=e678]: Rs. 1200
            - paragraph [ref=e679]: Regular Fit Straight Jeans
            - generic [ref=e680] [cursor=pointer]:
              - generic [ref=e681]: 
              - text: Add to cart
          - generic [ref=e682]:
            - heading [level=2] [ref=e683]: Rs. 1200
            - paragraph [ref=e684]: Regular Fit Straight Jeans
            - generic [ref=e685] [cursor=pointer]:
              - generic [ref=e686]: 
              - text: Add to cart
        - list [ref=e688]:
          - listitem [ref=e689]:
            - link [ref=e690] [cursor=pointer]:
              - /url: /product_details/35
              - generic [ref=e691]: 
              - text: View Product
      - generic [ref=e693]:
        - generic [ref=e694]:
          - generic [ref=e695]:
            - img [ref=e696]
            - heading [level=2] [ref=e697]: Rs. 1400
            - paragraph [ref=e698]: Grunt Blue Slim Fit Jeans
            - generic [ref=e699] [cursor=pointer]:
              - generic [ref=e700]: 
              - text: Add to cart
          - generic [ref=e701]:
            - heading [level=2] [ref=e702]: Rs. 1400
            - paragraph [ref=e703]: Grunt Blue Slim Fit Jeans
            - generic [ref=e704] [cursor=pointer]:
              - generic [ref=e705]: 
              - text: Add to cart
        - list [ref=e707]:
          - listitem [ref=e708]:
            - link [ref=e709] [cursor=pointer]:
              - /url: /product_details/37
              - generic [ref=e710]: 
              - text: View Product
      - generic [ref=e712]:
        - generic [ref=e713]:
          - generic [ref=e714]:
            - img [ref=e715]
            - heading [level=2] [ref=e716]: Rs. 2300
            - paragraph [ref=e717]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e718] [cursor=pointer]:
              - generic [ref=e719]: 
              - text: Add to cart
          - generic [ref=e720]:
            - heading [level=2] [ref=e721]: Rs. 2300
            - paragraph [ref=e722]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e723] [cursor=pointer]:
              - generic [ref=e724]: 
              - text: Add to cart
        - list [ref=e726]:
          - listitem [ref=e727]:
            - link [ref=e728] [cursor=pointer]:
              - /url: /product_details/38
              - generic [ref=e729]: 
              - text: View Product
      - generic [ref=e731]:
        - generic [ref=e732]:
          - generic [ref=e733]:
            - img [ref=e734]
            - heading [level=2] [ref=e735]: Rs. 3000
            - paragraph [ref=e736]: Cotton Silk Hand Block Print Saree
            - generic [ref=e737] [cursor=pointer]:
              - generic [ref=e738]: 
              - text: Add to cart
          - generic [ref=e739]:
            - heading [level=2] [ref=e740]: Rs. 3000
            - paragraph [ref=e741]: Cotton Silk Hand Block Print Saree
            - generic [ref=e742] [cursor=pointer]:
              - generic [ref=e743]: 
              - text: Add to cart
        - list [ref=e745]:
          - listitem [ref=e746]:
            - link [ref=e747] [cursor=pointer]:
              - /url: /product_details/39
              - generic [ref=e748]: 
              - text: View Product
      - generic [ref=e750]:
        - generic [ref=e751]:
          - generic [ref=e752]:
            - img [ref=e753]
            - heading [level=2] [ref=e754]: Rs. 3500
            - paragraph [ref=e755]: Rust Red Linen Saree
            - generic [ref=e756] [cursor=pointer]:
              - generic [ref=e757]: 
              - text: Add to cart
          - generic [ref=e758]:
            - heading [level=2] [ref=e759]: Rs. 3500
            - paragraph [ref=e760]: Rust Red Linen Saree
            - generic [ref=e761] [cursor=pointer]:
              - generic [ref=e762]: 
              - text: Add to cart
        - list [ref=e764]:
          - listitem [ref=e765]:
            - link [ref=e766] [cursor=pointer]:
              - /url: /product_details/40
              - generic [ref=e767]: 
              - text: View Product
      - generic [ref=e769]:
        - generic [ref=e770]:
          - generic [ref=e771]:
            - img [ref=e772]
            - heading [level=2] [ref=e773]: Rs. 5000
            - paragraph [ref=e774]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e775] [cursor=pointer]:
              - generic [ref=e776]: 
              - text: Add to cart
          - generic [ref=e777]:
            - heading [level=2] [ref=e778]: Rs. 5000
            - paragraph [ref=e779]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e780] [cursor=pointer]:
              - generic [ref=e781]: 
              - text: Add to cart
        - list [ref=e783]:
          - listitem [ref=e784]:
            - link [ref=e785] [cursor=pointer]:
              - /url: /product_details/41
              - generic [ref=e786]: 
              - text: View Product
      - generic [ref=e788]:
        - generic [ref=e789]:
          - generic [ref=e790]:
            - img [ref=e791]
            - heading [level=2] [ref=e792]: Rs. 1400
            - paragraph [ref=e793]: Lace Top For Women
            - generic [ref=e794] [cursor=pointer]:
              - generic [ref=e795]: 
              - text: Add to cart
          - generic [ref=e796]:
            - heading [level=2] [ref=e797]: Rs. 1400
            - paragraph [ref=e798]: Lace Top For Women
            - generic [ref=e799] [cursor=pointer]:
              - generic [ref=e800]: 
              - text: Add to cart
        - list [ref=e802]:
          - listitem [ref=e803]:
            - link [ref=e804] [cursor=pointer]:
              - /url: /product_details/42
              - generic [ref=e805]: 
              - text: View Product
      - generic [ref=e807]:
        - generic [ref=e808]:
          - generic [ref=e809]:
            - img [ref=e810]
            - heading [level=2] [ref=e811]: Rs. 1389
            - paragraph [ref=e812]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e813] [cursor=pointer]:
              - generic [ref=e814]: 
              - text: Add to cart
          - generic [ref=e815]:
            - heading [level=2] [ref=e816]: Rs. 1389
            - paragraph [ref=e817]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e818] [cursor=pointer]:
              - generic [ref=e819]: 
              - text: Add to cart
        - list [ref=e821]:
          - listitem [ref=e822]:
            - link [ref=e823] [cursor=pointer]:
              - /url: /product_details/43
              - generic [ref=e824]: 
              - text: View Product
  - insertion [ref=e826]
  - contentinfo [ref=e828]:
    - generic [ref=e833]:
      - heading [level=2] [ref=e834]: Subscription
      - generic [ref=e835]:
        - textbox [ref=e836]:
          - /placeholder: Your email address
        - button [ref=e837] [cursor=pointer]:
          - generic [ref=e838]: 
        - paragraph [ref=e839]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e843]: Copyright © 2021 All rights reserved
  - link [ref=e844] [cursor=pointer]:
    - /url: "#top"
    - generic [ref=e845]: 
```

# Test source

```ts
  1  | import {test, expect} from '@playwright/test';
  2  | import ProductsPage from '../../pages/products';
  3  | 
  4  | test ("Navigate to products page", async ({page}) => {
  5  |     const products = new ProductsPage(page);
  6  |     await products.navigate();
  7  |     await expect(page).toHaveTitle('Automation Exercise');
  8  |     await products.productsButton.click();
  9  |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  10 | })
  11 | 
  12 | test ("Search for a product", async ({page}) => {
  13 |     const search = new ProductsPage(page);
  14 |     await search.navigate();
  15 |     await expect(page).toHaveTitle('Automation Exercise');
  16 |     await search.productsButton.click();
  17 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  18 |     await search.searchInput.fill('Top');
  19 |     await search.searchButton.click();
  20 |     await expect(page.locator('//h2[@class="title text-center"]')).toHaveText('Searched Products');
  21 | })
  22 | 
  23 | test ("View product details", async ({page}) => {
  24 |     const viewProduct = new ProductsPage(page);
  25 |     await viewProduct.navigate();
  26 |     await expect(page).toHaveTitle('Automation Exercise');
  27 |     await viewProduct.productsButton.click();
  28 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  29 |     await viewProduct.viewProductButton.click();
> 30 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
  31 | })
  32 | 
  33 | test ("Add to cart from product details page", async ({page}) => {
  34 |     test.setTimeout(80000);
  35 |     const viewProductAddToCart = new ProductsPage(page);
  36 |     await viewProductAddToCart.navigate();
  37 |     await expect(page).toHaveTitle('Automation Exercise');
  38 |     await viewProductAddToCart.productsButton.click();
  39 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  40 |     await viewProductAddToCart.viewProductButton.click();
  41 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  42 |     await viewProductAddToCart.viewProductAddToCart.click();
  43 | })
  44 | 
  45 | 
  46 | test ("Add to cart from products page", async ({page}) => {
  47 |     test.setTimeout(80000);
  48 |     const addToCart = new ProductsPage(page);
  49 |     await addToCart.navigate();
  50 |     await expect(page).toHaveTitle('Automation Exercise');
  51 |     await addToCart.productsButton.click();
  52 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  53 |     await addToCart.addToCartButton.click();
  54 | })
  55 | 
  56 | test ("Add a product to cart and checkout", async ({page}) => {
  57 |     test.setTimeout(80000);
  58 |     const products = new ProductsPage(page);
  59 |     await products.navigate();
  60 |     await expect(page).toHaveTitle('Automation Exercise');
  61 |     await products.productsButton.click();
  62 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  63 |     await products.addToCartButton.click();
  64 |     await page.locator("//div[contains(@class,'modal-content')]//a[@href='/view_cart']").click();
  65 |     await expect(page).toHaveTitle('Automation Exercise - Checkout');
  66 |     await products.checkoutButton.click();
  67 |     // await expect(page).toHaveTitle('Automation Exercise - Checkout');
  68 |     // await products.placeOrderButton.click();
  69 | 
  70 | })
  71 | 
  72 | test ("Delete a product from cart", async ({page}) => {
  73 |     const products = new ProductsPage(page);
  74 |     await products.navigate();
  75 |     await expect(page).toHaveTitle('Automation Exercise');
  76 |     await products.productsButton.click();
  77 |     await products.addToCartButton.click();
  78 |     await page.locator("//div[contains(@class,'modal-content')]//a[@href='/view_cart']").click();
  79 |     await expect(page).toHaveTitle('Automation Exercise - Checkout');
  80 |     await products.deleteCartItemButton.click();
  81 |     await expect(page.locator("//b[text()='Cart is empty!']")).toBeVisible();
  82 | })
  83 | 
  84 | test("Increase product quantity in view products page", async ({page}) => {
  85 |     test.setTimeout(80000);
  86 |     const products = new ProductsPage(page);
  87 |     await products.navigate();
  88 |     await expect(page).toHaveTitle('Automation Exercise');
  89 |     await products.productsButton.click();
  90 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  91 |     await products.viewProductButton.click();
  92 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  93 |     await products.addquantityInput.fill('2');
  94 |     await products.viewProductAddToCart.click();
  95 | 
  96 | })
```
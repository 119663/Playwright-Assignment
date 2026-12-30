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
      - generic [ref=e68]:
        - heading [level=2] [ref=e69]: Brands
        - list [ref=e71]:
          - listitem [ref=e72]:
            - link [ref=e73] [cursor=pointer]:
              - /url: /brand_products/Polo
              - generic [ref=e74]: (6)
              - text: Polo
          - listitem [ref=e75]:
            - link [ref=e76] [cursor=pointer]:
              - /url: /brand_products/H&M
              - generic [ref=e77]: (5)
              - text: H&M
          - listitem [ref=e78]:
            - link [ref=e79] [cursor=pointer]:
              - /url: /brand_products/Madame
              - generic [ref=e80]: (5)
              - text: Madame
          - listitem [ref=e81]:
            - link [ref=e82] [cursor=pointer]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e83]: (3)
              - text: Mast & Harbour
          - listitem [ref=e84]:
            - link [ref=e85] [cursor=pointer]:
              - /url: /brand_products/Babyhug
              - generic [ref=e86]: (4)
              - text: Babyhug
          - listitem [ref=e87]:
            - link [ref=e88] [cursor=pointer]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e89]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e90]:
            - link [ref=e91] [cursor=pointer]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e92]: (3)
              - text: Kookie Kids
          - listitem [ref=e93]:
            - link [ref=e94] [cursor=pointer]:
              - /url: /brand_products/Biba
              - generic [ref=e95]: (5)
              - text: Biba
    - generic [ref=e97]:
      - heading [level=2] [ref=e98]: All Products
      - generic [ref=e100]:
        - generic [ref=e101]:
          - generic [ref=e102]:
            - img [ref=e103]
            - heading [level=2] [ref=e104]: Rs. 500
            - paragraph [ref=e105]:
              - link [ref=e106] [cursor=pointer]:
                - /url: "#"
                - img [ref=e107]
                - text: Blue Top
            - generic [ref=e109] [cursor=pointer]:
              - generic [ref=e110]: 
              - text: Add to cart
          - generic [ref=e111]:
            - heading [level=2] [ref=e112]: Rs. 500
            - paragraph [ref=e113]: Blue Top
            - generic [ref=e114] [cursor=pointer]:
              - generic [ref=e115]: 
              - text: Add to cart
        - list [ref=e117]:
          - listitem [ref=e118]:
            - link [ref=e119] [cursor=pointer]:
              - /url: /product_details/1
              - generic [ref=e120]: 
              - text: View Product
      - generic [ref=e122]:
        - generic [ref=e123]:
          - generic [ref=e124]:
            - img [ref=e125]
            - heading [level=2] [ref=e126]: Rs. 400
            - paragraph [ref=e127]:
              - link [ref=e128] [cursor=pointer]:
                - /url: "#"
                - img [ref=e129]
                - text: Men Tshirt
              - link [ref=e131] [cursor=pointer]:
                - img [ref=e133]
                - text: T-Shirt printing service
            - generic [ref=e135] [cursor=pointer]:
              - generic [ref=e136]: 
              - text: Add to cart
          - generic [ref=e137]:
            - heading [level=2] [ref=e138]: Rs. 400
            - paragraph [ref=e139]: Men Tshirt
            - generic [ref=e140] [cursor=pointer]:
              - generic [ref=e141]: 
              - text: Add to cart
        - list [ref=e143]:
          - listitem [ref=e144]:
            - link [ref=e145] [cursor=pointer]:
              - /url: /product_details/2
              - generic [ref=e146]: 
              - text: View Product
      - generic [ref=e148]:
        - generic [ref=e149]:
          - generic [ref=e150]:
            - img [ref=e151]
            - heading [level=2] [ref=e152]: Rs. 1000
            - paragraph [ref=e153]:
              - link [ref=e154] [cursor=pointer]:
                - /url: "#"
                - img [ref=e155]
                - text: Sleeveless Dress
            - generic [ref=e157] [cursor=pointer]:
              - generic [ref=e158]: 
              - text: Add to cart
          - generic [ref=e159]:
            - heading [level=2] [ref=e160]: Rs. 1000
            - paragraph [ref=e161]: Sleeveless Dress
            - generic [ref=e162] [cursor=pointer]:
              - generic [ref=e163]: 
              - text: Add to cart
        - list [ref=e165]:
          - listitem [ref=e166]:
            - link [ref=e167] [cursor=pointer]:
              - /url: /product_details/3
              - generic [ref=e168]: 
              - text: View Product
      - generic [ref=e170]:
        - generic [ref=e171]:
          - generic [ref=e172]:
            - img [ref=e173]
            - heading [level=2] [ref=e174]: Rs. 1500
            - paragraph [ref=e175]:
              - text: Stylish Dress
              - link [ref=e176] [cursor=pointer]:
                - img [ref=e178]
                - text: Online clothing store
            - generic [ref=e180] [cursor=pointer]:
              - generic [ref=e181]: 
              - text: Add to cart
          - generic [ref=e182]:
            - heading [level=2] [ref=e183]: Rs. 1500
            - paragraph [ref=e184]: Stylish Dress
            - generic [ref=e185] [cursor=pointer]:
              - generic [ref=e186]: 
              - text: Add to cart
        - list [ref=e188]:
          - listitem [ref=e189]:
            - link [ref=e190] [cursor=pointer]:
              - /url: /product_details/4
              - generic [ref=e191]: 
              - text: View Product
      - generic [ref=e193]:
        - generic [ref=e194]:
          - generic [ref=e195]:
            - img [ref=e196]
            - heading [level=2] [ref=e197]: Rs. 600
            - paragraph [ref=e198]: Winter Top
            - generic [ref=e199] [cursor=pointer]:
              - generic [ref=e200]: 
              - text: Add to cart
          - generic [ref=e201]:
            - heading [level=2] [ref=e202]: Rs. 600
            - paragraph [ref=e203]: Winter Top
            - generic [ref=e204] [cursor=pointer]:
              - generic [ref=e205]: 
              - text: Add to cart
        - list [ref=e207]:
          - listitem [ref=e208]:
            - link [ref=e209] [cursor=pointer]:
              - /url: /product_details/5
              - generic [ref=e210]: 
              - text: View Product
      - generic [ref=e212]:
        - generic [ref=e213]:
          - generic [ref=e214]:
            - img [ref=e215]
            - heading [level=2] [ref=e216]: Rs. 400
            - paragraph [ref=e217]: Summer White Top
            - generic [ref=e218] [cursor=pointer]:
              - generic [ref=e219]: 
              - text: Add to cart
          - generic [ref=e220]:
            - heading [level=2] [ref=e221]: Rs. 400
            - paragraph [ref=e222]: Summer White Top
            - generic [ref=e223] [cursor=pointer]:
              - generic [ref=e224]: 
              - text: Add to cart
        - list [ref=e226]:
          - listitem [ref=e227]:
            - link [ref=e228] [cursor=pointer]:
              - /url: /product_details/6
              - generic [ref=e229]: 
              - text: View Product
      - generic [ref=e231]:
        - generic [ref=e232]:
          - generic [ref=e233]:
            - img [ref=e234]
            - heading [level=2] [ref=e235]: Rs. 1000
            - paragraph [ref=e236]:
              - text: Madame Top For Women
              - link [ref=e237] [cursor=pointer]:
                - img [ref=e239]
                - text: Women's fashion boutique
            - generic [ref=e241] [cursor=pointer]:
              - generic [ref=e242]: 
              - text: Add to cart
          - generic [ref=e243]:
            - heading [level=2] [ref=e244]: Rs. 1000
            - paragraph [ref=e245]: Madame Top For Women
            - generic [ref=e246] [cursor=pointer]:
              - generic [ref=e247]: 
              - text: Add to cart
        - list [ref=e249]:
          - listitem [ref=e250]:
            - link [ref=e251] [cursor=pointer]:
              - /url: /product_details/7
              - generic [ref=e252]: 
              - text: View Product
      - generic [ref=e254]:
        - generic [ref=e255]:
          - generic [ref=e256]:
            - img [ref=e257]
            - heading [level=2] [ref=e258]: Rs. 700
            - paragraph [ref=e259]: Fancy Green Top
            - generic [ref=e260] [cursor=pointer]:
              - generic [ref=e261]: 
              - text: Add to cart
          - generic [ref=e262]:
            - heading [level=2] [ref=e263]: Rs. 700
            - paragraph [ref=e264]: Fancy Green Top
            - generic [ref=e265] [cursor=pointer]:
              - generic [ref=e266]: 
              - text: Add to cart
        - list [ref=e268]:
          - listitem [ref=e269]:
            - link [ref=e270] [cursor=pointer]:
              - /url: /product_details/8
              - generic [ref=e271]: 
              - text: View Product
      - generic [ref=e273]:
        - generic [ref=e274]:
          - generic [ref=e275]:
            - img [ref=e276]
            - heading [level=2] [ref=e277]: Rs. 499
            - paragraph [ref=e278]: Sleeves Printed Top - White
            - generic [ref=e279] [cursor=pointer]:
              - generic [ref=e280]: 
              - text: Add to cart
          - generic [ref=e281]:
            - heading [level=2] [ref=e282]: Rs. 499
            - paragraph [ref=e283]: Sleeves Printed Top - White
            - generic [ref=e284] [cursor=pointer]:
              - generic [ref=e285]: 
              - text: Add to cart
        - list [ref=e287]:
          - listitem [ref=e288]:
            - link [ref=e289] [cursor=pointer]:
              - /url: /product_details/11
              - generic [ref=e290]: 
              - text: View Product
      - generic [ref=e292]:
        - generic [ref=e293]:
          - generic [ref=e294]:
            - img [ref=e295]
            - heading [level=2] [ref=e296]: Rs. 359
            - paragraph [ref=e297]:
              - text: Half Sleeves Top Schiffli Detailing - Pink
              - link [ref=e298] [cursor=pointer]:
                - img [ref=e300]
                - text: Sleeveless top variations
            - generic [ref=e302] [cursor=pointer]:
              - generic [ref=e303]: 
              - text: Add to cart
          - generic [ref=e304]:
            - heading [level=2] [ref=e305]: Rs. 359
            - paragraph [ref=e306]: Half Sleeves Top Schiffli Detailing - Pink
            - generic [ref=e307] [cursor=pointer]:
              - generic [ref=e308]: 
              - text: Add to cart
        - list [ref=e310]:
          - listitem [ref=e311]:
            - link [ref=e312] [cursor=pointer]:
              - /url: /product_details/12
              - generic [ref=e313]: 
              - text: View Product
      - generic [ref=e315]:
        - generic [ref=e316]:
          - generic [ref=e317]:
            - img [ref=e318]
            - heading [level=2] [ref=e319]: Rs. 278
            - paragraph [ref=e320]: Frozen Tops For Kids
            - generic [ref=e321] [cursor=pointer]:
              - generic [ref=e322]: 
              - text: Add to cart
          - generic [ref=e323]:
            - heading [level=2] [ref=e324]: Rs. 278
            - paragraph [ref=e325]: Frozen Tops For Kids
            - generic [ref=e326] [cursor=pointer]:
              - generic [ref=e327]: 
              - text: Add to cart
        - list [ref=e329]:
          - listitem [ref=e330]:
            - link [ref=e331] [cursor=pointer]:
              - /url: /product_details/13
              - generic [ref=e332]: 
              - text: View Product
      - generic [ref=e334]:
        - generic [ref=e335]:
          - generic [ref=e336]:
            - img [ref=e337]
            - heading [level=2] [ref=e338]: Rs. 679
            - paragraph [ref=e339]: Full Sleeves Top Cherry - Pink
            - generic [ref=e340] [cursor=pointer]:
              - generic [ref=e341]: 
              - text: Add to cart
          - generic [ref=e342]:
            - heading [level=2] [ref=e343]: Rs. 679
            - paragraph [ref=e344]: Full Sleeves Top Cherry - Pink
            - generic [ref=e345] [cursor=pointer]:
              - generic [ref=e346]: 
              - text: Add to cart
        - list [ref=e348]:
          - listitem [ref=e349]:
            - link [ref=e350] [cursor=pointer]:
              - /url: /product_details/14
              - generic [ref=e351]: 
              - text: View Product
      - generic [ref=e353]:
        - generic [ref=e354]:
          - generic [ref=e355]:
            - img [ref=e356]
            - heading [level=2] [ref=e357]: Rs. 315
            - paragraph [ref=e358]: Printed Off Shoulder Top - White
            - generic [ref=e359] [cursor=pointer]:
              - generic [ref=e360]: 
              - text: Add to cart
          - generic [ref=e361]:
            - heading [level=2] [ref=e362]: Rs. 315
            - paragraph [ref=e363]: Printed Off Shoulder Top - White
            - generic [ref=e364] [cursor=pointer]:
              - generic [ref=e365]: 
              - text: Add to cart
        - list [ref=e367]:
          - listitem [ref=e368]:
            - link [ref=e369] [cursor=pointer]:
              - /url: /product_details/15
              - generic [ref=e370]: 
              - text: View Product
      - generic [ref=e372]:
        - generic [ref=e373]:
          - generic [ref=e374]:
            - img [ref=e375]
            - heading [level=2] [ref=e376]: Rs. 478
            - paragraph [ref=e377]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e378] [cursor=pointer]:
              - generic [ref=e379]: 
              - text: Add to cart
          - generic [ref=e380]:
            - heading [level=2] [ref=e381]: Rs. 478
            - paragraph [ref=e382]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e383] [cursor=pointer]:
              - generic [ref=e384]: 
              - text: Add to cart
        - list [ref=e386]:
          - listitem [ref=e387]:
            - link [ref=e388] [cursor=pointer]:
              - /url: /product_details/16
              - generic [ref=e389]: 
              - text: View Product
      - generic [ref=e391]:
        - generic [ref=e392]:
          - generic [ref=e393]:
            - img [ref=e394]
            - heading [level=2] [ref=e395]: Rs. 1200
            - paragraph [ref=e396]:
              - text: Little Girls Mr. Panda Shirt
              - link [ref=e397] [cursor=pointer]:
                - img [ref=e399]
                - text: Custom shirt design
            - generic [ref=e401] [cursor=pointer]:
              - generic [ref=e402]: 
              - text: Add to cart
          - generic [ref=e403]:
            - heading [level=2] [ref=e404]: Rs. 1200
            - paragraph [ref=e405]: Little Girls Mr. Panda Shirt
            - generic [ref=e406] [cursor=pointer]:
              - generic [ref=e407]: 
              - text: Add to cart
        - list [ref=e409]:
          - listitem [ref=e410]:
            - link [ref=e411] [cursor=pointer]:
              - /url: /product_details/18
              - generic [ref=e412]: 
              - text: View Product
      - generic [ref=e414]:
        - generic [ref=e415]:
          - generic [ref=e416]:
            - img [ref=e417]
            - heading [level=2] [ref=e418]: Rs. 1050
            - paragraph [ref=e419]:
              - text: Sleeveless Unicorn Patch Gown - Pink
              - link [ref=e420] [cursor=pointer]:
                - img [ref=e422]
                - text: Sleeveless dress collection
            - generic [ref=e424] [cursor=pointer]:
              - generic [ref=e425]: 
              - text: Add to cart
          - generic [ref=e426]:
            - heading [level=2] [ref=e427]: Rs. 1050
            - paragraph [ref=e428]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e429] [cursor=pointer]:
              - generic [ref=e430]: 
              - text: Add to cart
        - list [ref=e432]:
          - listitem [ref=e433]:
            - link [ref=e434] [cursor=pointer]:
              - /url: /product_details/19
              - generic [ref=e435]: 
              - text: View Product
      - generic [ref=e437]:
        - generic [ref=e438]:
          - generic [ref=e439]:
            - img [ref=e440]
            - heading [level=2] [ref=e441]: Rs. 1190
            - paragraph [ref=e442]: Cotton Mull Embroidered Dress
            - generic [ref=e443] [cursor=pointer]:
              - generic [ref=e444]: 
              - text: Add to cart
          - generic [ref=e445]:
            - heading [level=2] [ref=e446]: Rs. 1190
            - paragraph [ref=e447]: Cotton Mull Embroidered Dress
            - generic [ref=e448] [cursor=pointer]:
              - generic [ref=e449]: 
              - text: Add to cart
        - list [ref=e451]:
          - listitem [ref=e452]:
            - link [ref=e453] [cursor=pointer]:
              - /url: /product_details/20
              - generic [ref=e454]: 
              - text: View Product
      - generic [ref=e456]:
        - generic [ref=e457]:
          - generic [ref=e458]:
            - img [ref=e459]
            - heading [level=2] [ref=e460]: Rs. 1530
            - paragraph [ref=e461]: Blue Cotton Indie Mickey Dress
            - generic [ref=e462] [cursor=pointer]:
              - generic [ref=e463]: 
              - text: Add to cart
          - generic [ref=e464]:
            - heading [level=2] [ref=e465]: Rs. 1530
            - paragraph [ref=e466]: Blue Cotton Indie Mickey Dress
            - generic [ref=e467] [cursor=pointer]:
              - generic [ref=e468]: 
              - text: Add to cart
        - list [ref=e470]:
          - listitem [ref=e471]:
            - link [ref=e472] [cursor=pointer]:
              - /url: /product_details/21
              - generic [ref=e473]: 
              - text: View Product
      - generic [ref=e475]:
        - generic [ref=e476]:
          - generic [ref=e477]:
            - img [ref=e478]
            - heading [level=2] [ref=e479]: Rs. 1600
            - paragraph [ref=e480]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e481] [cursor=pointer]:
              - generic [ref=e482]: 
              - text: Add to cart
          - generic [ref=e483]:
            - heading [level=2] [ref=e484]: Rs. 1600
            - paragraph [ref=e485]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e486] [cursor=pointer]:
              - generic [ref=e487]: 
              - text: Add to cart
        - list [ref=e489]:
          - listitem [ref=e490]:
            - link [ref=e491] [cursor=pointer]:
              - /url: /product_details/22
              - generic [ref=e492]: 
              - text: View Product
      - generic [ref=e494]:
        - generic [ref=e495]:
          - generic [ref=e496]:
            - img [ref=e497]
            - heading [level=2] [ref=e498]: Rs. 1100
            - paragraph [ref=e499]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e500] [cursor=pointer]:
              - generic [ref=e501]: 
              - text: Add to cart
          - generic [ref=e502]:
            - heading [level=2] [ref=e503]: Rs. 1100
            - paragraph [ref=e504]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e505] [cursor=pointer]:
              - generic [ref=e506]: 
              - text: Add to cart
        - list [ref=e508]:
          - listitem [ref=e509]:
            - link [ref=e510] [cursor=pointer]:
              - /url: /product_details/23
              - generic [ref=e511]: 
              - text: View Product
      - generic [ref=e513]:
        - generic [ref=e514]:
          - generic [ref=e515]:
            - img [ref=e516]
            - heading [level=2] [ref=e517]: Rs. 849
            - paragraph [ref=e518]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e519] [cursor=pointer]:
              - generic [ref=e520]: 
              - text: Add to cart
          - generic [ref=e521]:
            - heading [level=2] [ref=e522]: Rs. 849
            - paragraph [ref=e523]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e524] [cursor=pointer]:
              - generic [ref=e525]: 
              - text: Add to cart
        - list [ref=e527]:
          - listitem [ref=e528]:
            - link [ref=e529] [cursor=pointer]:
              - /url: /product_details/24
              - generic [ref=e530]: 
              - text: View Product
      - generic [ref=e532]:
        - generic [ref=e533]:
          - generic [ref=e534]:
            - img [ref=e535]
            - heading [level=2] [ref=e536]: Rs. 1299
            - paragraph [ref=e537]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e538] [cursor=pointer]:
              - generic [ref=e539]: 
              - text: Add to cart
          - generic [ref=e540]:
            - heading [level=2] [ref=e541]: Rs. 1299
            - paragraph [ref=e542]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e543] [cursor=pointer]:
              - generic [ref=e544]: 
              - text: Add to cart
        - list [ref=e546]:
          - listitem [ref=e547]:
            - link [ref=e548] [cursor=pointer]:
              - /url: /product_details/28
              - generic [ref=e549]: 
              - text: View Product
      - generic [ref=e551]:
        - generic [ref=e552]:
          - generic [ref=e553]:
            - img [ref=e554]
            - heading [level=2] [ref=e555]: Rs. 1000
            - paragraph [ref=e556]: Green Side Placket Detail T-Shirt
            - generic [ref=e557] [cursor=pointer]:
              - generic [ref=e558]: 
              - text: Add to cart
          - generic [ref=e559]:
            - heading [level=2] [ref=e560]: Rs. 1000
            - paragraph [ref=e561]: Green Side Placket Detail T-Shirt
            - generic [ref=e562] [cursor=pointer]:
              - generic [ref=e563]: 
              - text: Add to cart
        - list [ref=e565]:
          - listitem [ref=e566]:
            - link [ref=e567] [cursor=pointer]:
              - /url: /product_details/29
              - generic [ref=e568]: 
              - text: View Product
      - generic [ref=e570]:
        - generic [ref=e571]:
          - generic [ref=e572]:
            - img [ref=e573]
            - heading [level=2] [ref=e574]: Rs. 1500
            - paragraph [ref=e575]: Premium Polo T-Shirts
            - generic [ref=e576] [cursor=pointer]:
              - generic [ref=e577]: 
              - text: Add to cart
          - generic [ref=e578]:
            - heading [level=2] [ref=e579]: Rs. 1500
            - paragraph [ref=e580]: Premium Polo T-Shirts
            - generic [ref=e581] [cursor=pointer]:
              - generic [ref=e582]: 
              - text: Add to cart
        - list [ref=e584]:
          - listitem [ref=e585]:
            - link [ref=e586] [cursor=pointer]:
              - /url: /product_details/30
              - generic [ref=e587]: 
              - text: View Product
      - generic [ref=e589]:
        - generic [ref=e590]:
          - generic [ref=e591]:
            - img [ref=e592]
            - heading [level=2] [ref=e593]: Rs. 850
            - paragraph [ref=e594]: Pure Cotton Neon Green Tshirt
            - generic [ref=e595] [cursor=pointer]:
              - generic [ref=e596]: 
              - text: Add to cart
          - generic [ref=e597]:
            - heading [level=2] [ref=e598]: Rs. 850
            - paragraph [ref=e599]: Pure Cotton Neon Green Tshirt
            - generic [ref=e600] [cursor=pointer]:
              - generic [ref=e601]: 
              - text: Add to cart
        - list [ref=e603]:
          - listitem [ref=e604]:
            - link [ref=e605] [cursor=pointer]:
              - /url: /product_details/31
              - generic [ref=e606]: 
              - text: View Product
      - generic [ref=e608]:
        - generic [ref=e609]:
          - generic [ref=e610]:
            - img [ref=e611]
            - heading [level=2] [ref=e612]: Rs. 799
            - paragraph [ref=e613]: Soft Stretch Jeans
            - generic [ref=e614] [cursor=pointer]:
              - generic [ref=e615]: 
              - text: Add to cart
          - generic [ref=e616]:
            - heading [level=2] [ref=e617]: Rs. 799
            - paragraph [ref=e618]: Soft Stretch Jeans
            - generic [ref=e619] [cursor=pointer]:
              - generic [ref=e620]: 
              - text: Add to cart
        - list [ref=e622]:
          - listitem [ref=e623]:
            - link [ref=e624] [cursor=pointer]:
              - /url: /product_details/33
              - generic [ref=e625]: 
              - text: View Product
      - generic [ref=e627]:
        - generic [ref=e628]:
          - generic [ref=e629]:
            - img [ref=e630]
            - heading [level=2] [ref=e631]: Rs. 1200
            - paragraph [ref=e632]: Regular Fit Straight Jeans
            - generic [ref=e633] [cursor=pointer]:
              - generic [ref=e634]: 
              - text: Add to cart
          - generic [ref=e635]:
            - heading [level=2] [ref=e636]: Rs. 1200
            - paragraph [ref=e637]: Regular Fit Straight Jeans
            - generic [ref=e638] [cursor=pointer]:
              - generic [ref=e639]: 
              - text: Add to cart
        - list [ref=e641]:
          - listitem [ref=e642]:
            - link [ref=e643] [cursor=pointer]:
              - /url: /product_details/35
              - generic [ref=e644]: 
              - text: View Product
      - generic [ref=e646]:
        - generic [ref=e647]:
          - generic [ref=e648]:
            - img [ref=e649]
            - heading [level=2] [ref=e650]: Rs. 1400
            - paragraph [ref=e651]: Grunt Blue Slim Fit Jeans
            - generic [ref=e652] [cursor=pointer]:
              - generic [ref=e653]: 
              - text: Add to cart
          - generic [ref=e654]:
            - heading [level=2] [ref=e655]: Rs. 1400
            - paragraph [ref=e656]: Grunt Blue Slim Fit Jeans
            - generic [ref=e657] [cursor=pointer]:
              - generic [ref=e658]: 
              - text: Add to cart
        - list [ref=e660]:
          - listitem [ref=e661]:
            - link [ref=e662] [cursor=pointer]:
              - /url: /product_details/37
              - generic [ref=e663]: 
              - text: View Product
      - generic [ref=e665]:
        - generic [ref=e666]:
          - generic [ref=e667]:
            - img [ref=e668]
            - heading [level=2] [ref=e669]: Rs. 2300
            - paragraph [ref=e670]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e671] [cursor=pointer]:
              - generic [ref=e672]: 
              - text: Add to cart
          - generic [ref=e673]:
            - heading [level=2] [ref=e674]: Rs. 2300
            - paragraph [ref=e675]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e676] [cursor=pointer]:
              - generic [ref=e677]: 
              - text: Add to cart
        - list [ref=e679]:
          - listitem [ref=e680]:
            - link [ref=e681] [cursor=pointer]:
              - /url: /product_details/38
              - generic [ref=e682]: 
              - text: View Product
      - generic [ref=e684]:
        - generic [ref=e685]:
          - generic [ref=e686]:
            - img [ref=e687]
            - heading [level=2] [ref=e688]: Rs. 3000
            - paragraph [ref=e689]: Cotton Silk Hand Block Print Saree
            - generic [ref=e690] [cursor=pointer]:
              - generic [ref=e691]: 
              - text: Add to cart
          - generic [ref=e692]:
            - heading [level=2] [ref=e693]: Rs. 3000
            - paragraph [ref=e694]: Cotton Silk Hand Block Print Saree
            - generic [ref=e695] [cursor=pointer]:
              - generic [ref=e696]: 
              - text: Add to cart
        - list [ref=e698]:
          - listitem [ref=e699]:
            - link [ref=e700] [cursor=pointer]:
              - /url: /product_details/39
              - generic [ref=e701]: 
              - text: View Product
      - generic [ref=e703]:
        - generic [ref=e704]:
          - generic [ref=e705]:
            - img [ref=e706]
            - heading [level=2] [ref=e707]: Rs. 3500
            - paragraph [ref=e708]: Rust Red Linen Saree
            - generic [ref=e709] [cursor=pointer]:
              - generic [ref=e710]: 
              - text: Add to cart
          - generic [ref=e711]:
            - heading [level=2] [ref=e712]: Rs. 3500
            - paragraph [ref=e713]: Rust Red Linen Saree
            - generic [ref=e714] [cursor=pointer]:
              - generic [ref=e715]: 
              - text: Add to cart
        - list [ref=e717]:
          - listitem [ref=e718]:
            - link [ref=e719] [cursor=pointer]:
              - /url: /product_details/40
              - generic [ref=e720]: 
              - text: View Product
      - generic [ref=e722]:
        - generic [ref=e723]:
          - generic [ref=e724]:
            - img [ref=e725]
            - heading [level=2] [ref=e726]: Rs. 5000
            - paragraph [ref=e727]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e728] [cursor=pointer]:
              - generic [ref=e729]: 
              - text: Add to cart
          - generic [ref=e730]:
            - heading [level=2] [ref=e731]: Rs. 5000
            - paragraph [ref=e732]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e733] [cursor=pointer]:
              - generic [ref=e734]: 
              - text: Add to cart
        - list [ref=e736]:
          - listitem [ref=e737]:
            - link [ref=e738] [cursor=pointer]:
              - /url: /product_details/41
              - generic [ref=e739]: 
              - text: View Product
      - generic [ref=e741]:
        - generic [ref=e742]:
          - generic [ref=e743]:
            - img [ref=e744]
            - heading [level=2] [ref=e745]: Rs. 1400
            - paragraph [ref=e746]: Lace Top For Women
            - generic [ref=e747] [cursor=pointer]:
              - generic [ref=e748]: 
              - text: Add to cart
          - generic [ref=e749]:
            - heading [level=2] [ref=e750]: Rs. 1400
            - paragraph [ref=e751]: Lace Top For Women
            - generic [ref=e752] [cursor=pointer]:
              - generic [ref=e753]: 
              - text: Add to cart
        - list [ref=e755]:
          - listitem [ref=e756]:
            - link [ref=e757] [cursor=pointer]:
              - /url: /product_details/42
              - generic [ref=e758]: 
              - text: View Product
      - generic [ref=e760]:
        - generic [ref=e761]:
          - generic [ref=e762]:
            - img [ref=e763]
            - heading [level=2] [ref=e764]: Rs. 1389
            - paragraph [ref=e765]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e766] [cursor=pointer]:
              - generic [ref=e767]: 
              - text: Add to cart
          - generic [ref=e768]:
            - heading [level=2] [ref=e769]: Rs. 1389
            - paragraph [ref=e770]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e771] [cursor=pointer]:
              - generic [ref=e772]: 
              - text: Add to cart
        - list [ref=e774]:
          - listitem [ref=e775]:
            - link [ref=e776] [cursor=pointer]:
              - /url: /product_details/43
              - generic [ref=e777]: 
              - text: View Product
  - insertion [ref=e779]
  - contentinfo [ref=e781]:
    - generic [ref=e786]:
      - heading [level=2] [ref=e787]: Subscription
      - generic [ref=e788]:
        - textbox [ref=e789]:
          - /placeholder: Your email address
        - button [ref=e790] [cursor=pointer]:
          - generic [ref=e791]: 
        - paragraph [ref=e792]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e796]: Copyright © 2021 All rights reserved
  - link [ref=e797] [cursor=pointer]:
    - /url: "#top"
    - generic [ref=e798]: 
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
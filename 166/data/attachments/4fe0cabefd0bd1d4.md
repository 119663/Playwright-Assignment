# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Increase product quantity in view products page
- Location: tests/ui/products.spec.ts:84:5

# Error details

```
Error: expect(page).toHaveTitle(expected) failed

Expected: "Automation Exercise - All Products"
Received: "Automation Exercise"
Timeout:  5000ms

Call log:
  - Expect "toHaveTitle" with timeout 5000ms
    14 × unexpected value "Automation Exercise"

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
  - generic [ref=e41]:
    - list [ref=e42]:
      - listitem [ref=e43] [cursor=pointer]
      - listitem [ref=e44] [cursor=pointer]
      - listitem [ref=e45] [cursor=pointer]
    - generic [ref=e46]:
      - generic [ref=e47]:
        - heading [level=1] [ref=e48]: AutomationExercise
        - heading [level=2] [ref=e49]: Full-Fledged practice website for Automation Engineers
        - paragraph [ref=e50]: All QA engineers can use this website for automation practice and API testing either they are at beginner or advance level. This is for everybody to help them brush up their automation skills.
        - link [ref=e51] [cursor=pointer]:
          - /url: /test_cases
          - button [ref=e52]: Test Cases
        - link [ref=e53] [cursor=pointer]:
          - /url: /api_list
          - button [ref=e54]: APIs list for practice
      - img [ref=e56]
    - link [ref=e57] [cursor=pointer]:
      - /url: "#slider-carousel"
      - generic [ref=e58]: 
    - link [ref=e59] [cursor=pointer]:
      - /url: "#slider-carousel"
      - generic [ref=e60]: 
  - generic [ref=e63]:
    - generic [ref=e65]:
      - heading [level=2] [ref=e66]: Category
      - generic [ref=e67]:
        - heading [level=4] [ref=e70]:
          - link [ref=e71] [cursor=pointer]:
            - /url: "#Women"
            - generic [ref=e73]: 
            - text: Women
        - heading [level=4] [ref=e76]:
          - link [ref=e77] [cursor=pointer]:
            - /url: "#Men"
            - generic [ref=e79]: 
            - text: Men
        - heading [level=4] [ref=e82]:
          - link [ref=e83] [cursor=pointer]:
            - /url: "#Kids"
            - generic [ref=e85]: 
            - text: Kids
      - generic [ref=e86]:
        - heading [level=2] [ref=e87]: Brands
        - list [ref=e89]:
          - listitem [ref=e90]:
            - link [ref=e91] [cursor=pointer]:
              - /url: /brand_products/Polo
              - generic [ref=e92]: (6)
              - text: Polo
          - listitem [ref=e93]:
            - link [ref=e94] [cursor=pointer]:
              - /url: /brand_products/H&M
              - generic [ref=e95]: (5)
              - text: H&M
          - listitem [ref=e96]:
            - link [ref=e97] [cursor=pointer]:
              - /url: /brand_products/Madame
              - generic [ref=e98]: (5)
              - text: Madame
          - listitem [ref=e99]:
            - link [ref=e100] [cursor=pointer]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e101]: (3)
              - text: Mast & Harbour
          - listitem [ref=e102]:
            - link [ref=e103] [cursor=pointer]:
              - /url: /brand_products/Babyhug
              - generic [ref=e104]: (4)
              - text: Babyhug
          - listitem [ref=e105]:
            - link [ref=e106] [cursor=pointer]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e107]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e108]:
            - link [ref=e109] [cursor=pointer]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e110]: (3)
              - text: Kookie Kids
          - listitem [ref=e111]:
            - link [ref=e112] [cursor=pointer]:
              - /url: /brand_products/Biba
              - generic [ref=e113]: (5)
              - text: Biba
    - generic [ref=e114]:
      - generic [ref=e115]:
        - heading [level=2] [ref=e116]: Features Items
        - generic [ref=e118]:
          - generic [ref=e119]:
            - generic [ref=e120]:
              - img [ref=e121]
              - heading [level=2] [ref=e122]: Rs. 500
              - paragraph [ref=e123]:
                - link [ref=e124] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e125]
                  - text: Blue Top
              - generic [ref=e127] [cursor=pointer]:
                - generic [ref=e128]: 
                - text: Add to cart
            - generic [ref=e129]:
              - heading [level=2] [ref=e130]: Rs. 500
              - paragraph [ref=e131]: Blue Top
              - generic [ref=e132] [cursor=pointer]:
                - generic [ref=e133]: 
                - text: Add to cart
          - list [ref=e135]:
            - listitem [ref=e136]:
              - link [ref=e137] [cursor=pointer]:
                - /url: /product_details/1
                - generic [ref=e138]: 
                - text: View Product
        - generic [ref=e140]:
          - generic [ref=e141]:
            - generic [ref=e142]:
              - img [ref=e143]
              - heading [level=2] [ref=e144]: Rs. 400
              - paragraph [ref=e145]:
                - link [ref=e146] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e147]
                  - text: Men Tshirt
                - link [ref=e149] [cursor=pointer]:
                  - img [ref=e151]
                  - text: T-Shirt E-commerce
              - generic [ref=e153] [cursor=pointer]:
                - generic [ref=e154]: 
                - text: Add to cart
            - generic [ref=e155]:
              - heading [level=2] [ref=e156]: Rs. 400
              - paragraph [ref=e157]: Men Tshirt
              - generic [ref=e158] [cursor=pointer]:
                - generic [ref=e159]: 
                - text: Add to cart
          - list [ref=e161]:
            - listitem [ref=e162]:
              - link [ref=e163] [cursor=pointer]:
                - /url: /product_details/2
                - generic [ref=e164]: 
                - text: View Product
        - generic [ref=e166]:
          - generic [ref=e167]:
            - generic [ref=e168]:
              - img [ref=e169]
              - heading [level=2] [ref=e170]: Rs. 1000
              - paragraph [ref=e171]:
                - link [ref=e172] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e173]
                  - text: Sleeveless Dress
              - generic [ref=e175] [cursor=pointer]:
                - generic [ref=e176]: 
                - text: Add to cart
            - generic [ref=e177]:
              - heading [level=2] [ref=e178]: Rs. 1000
              - paragraph [ref=e179]: Sleeveless Dress
              - generic [ref=e180] [cursor=pointer]:
                - generic [ref=e181]: 
                - text: Add to cart
          - list [ref=e183]:
            - listitem [ref=e184]:
              - link [ref=e185] [cursor=pointer]:
                - /url: /product_details/3
                - generic [ref=e186]: 
                - text: View Product
        - generic [ref=e188]:
          - generic [ref=e189]:
            - generic [ref=e190]:
              - img [ref=e191]
              - heading [level=2] [ref=e192]: Rs. 1500
              - paragraph [ref=e193]:
                - text: Stylish Dress
                - link [ref=e194] [cursor=pointer]:
                  - img [ref=e196]
                  - text: Dress E-commerce
              - generic [ref=e198] [cursor=pointer]:
                - generic [ref=e199]: 
                - text: Add to cart
            - generic [ref=e200]:
              - heading [level=2] [ref=e201]: Rs. 1500
              - paragraph [ref=e202]: Stylish Dress
              - generic [ref=e203] [cursor=pointer]:
                - generic [ref=e204]: 
                - text: Add to cart
          - list [ref=e206]:
            - listitem [ref=e207]:
              - link [ref=e208] [cursor=pointer]:
                - /url: /product_details/4
                - generic [ref=e209]: 
                - text: View Product
        - generic [ref=e211]:
          - generic [ref=e212]:
            - generic [ref=e213]:
              - img [ref=e214]
              - heading [level=2] [ref=e215]: Rs. 600
              - paragraph [ref=e216]: Winter Top
              - generic [ref=e217] [cursor=pointer]:
                - generic [ref=e218]: 
                - text: Add to cart
            - generic [ref=e219]:
              - heading [level=2] [ref=e220]: Rs. 600
              - paragraph [ref=e221]: Winter Top
              - generic [ref=e222] [cursor=pointer]:
                - generic [ref=e223]: 
                - text: Add to cart
          - list [ref=e225]:
            - listitem [ref=e226]:
              - link [ref=e227] [cursor=pointer]:
                - /url: /product_details/5
                - generic [ref=e228]: 
                - text: View Product
        - generic [ref=e230]:
          - generic [ref=e231]:
            - generic [ref=e232]:
              - img [ref=e233]
              - heading [level=2] [ref=e234]: Rs. 400
              - paragraph [ref=e235]: Summer White Top
              - generic [ref=e236] [cursor=pointer]:
                - generic [ref=e237]: 
                - text: Add to cart
            - generic [ref=e238]:
              - heading [level=2] [ref=e239]: Rs. 400
              - paragraph [ref=e240]: Summer White Top
              - generic [ref=e241] [cursor=pointer]:
                - generic [ref=e242]: 
                - text: Add to cart
          - list [ref=e244]:
            - listitem [ref=e245]:
              - link [ref=e246] [cursor=pointer]:
                - /url: /product_details/6
                - generic [ref=e247]: 
                - text: View Product
        - generic [ref=e249]:
          - generic [ref=e250]:
            - generic [ref=e251]:
              - img [ref=e252]
              - heading [level=2] [ref=e253]: Rs. 1000
              - paragraph [ref=e254]: Madame Top For Women
              - generic [ref=e255] [cursor=pointer]:
                - generic [ref=e256]: 
                - text: Add to cart
            - generic [ref=e257]:
              - heading [level=2] [ref=e258]: Rs. 1000
              - paragraph [ref=e259]: Madame Top For Women
              - generic [ref=e260] [cursor=pointer]:
                - generic [ref=e261]: 
                - text: Add to cart
          - list [ref=e263]:
            - listitem [ref=e264]:
              - link [ref=e265] [cursor=pointer]:
                - /url: /product_details/7
                - generic [ref=e266]: 
                - text: View Product
        - generic [ref=e268]:
          - generic [ref=e269]:
            - generic [ref=e270]:
              - img [ref=e271]
              - heading [level=2] [ref=e272]: Rs. 700
              - paragraph [ref=e273]: Fancy Green Top
              - generic [ref=e274] [cursor=pointer]:
                - generic [ref=e275]: 
                - text: Add to cart
            - generic [ref=e276]:
              - heading [level=2] [ref=e277]: Rs. 700
              - paragraph [ref=e278]: Fancy Green Top
              - generic [ref=e279] [cursor=pointer]:
                - generic [ref=e280]: 
                - text: Add to cart
          - list [ref=e282]:
            - listitem [ref=e283]:
              - link [ref=e284] [cursor=pointer]:
                - /url: /product_details/8
                - generic [ref=e285]: 
                - text: View Product
        - generic [ref=e287]:
          - generic [ref=e288]:
            - generic [ref=e289]:
              - img [ref=e290]
              - heading [level=2] [ref=e291]: Rs. 499
              - paragraph [ref=e292]: Sleeves Printed Top - White
              - generic [ref=e293] [cursor=pointer]:
                - generic [ref=e294]: 
                - text: Add to cart
            - generic [ref=e295]:
              - heading [level=2] [ref=e296]: Rs. 499
              - paragraph [ref=e297]: Sleeves Printed Top - White
              - generic [ref=e298] [cursor=pointer]:
                - generic [ref=e299]: 
                - text: Add to cart
          - list [ref=e301]:
            - listitem [ref=e302]:
              - link [ref=e303] [cursor=pointer]:
                - /url: /product_details/11
                - generic [ref=e304]: 
                - text: View Product
        - generic [ref=e306]:
          - generic [ref=e307]:
            - generic [ref=e308]:
              - img [ref=e309]
              - heading [level=2] [ref=e310]: Rs. 359
              - paragraph [ref=e311]:
                - text: Half Sleeves Top Schiffli Detailing - Pink
                - link [ref=e312] [cursor=pointer]:
                  - img [ref=e314]
                  - text: Sleeved Tops Sales
              - generic [ref=e316] [cursor=pointer]:
                - generic [ref=e317]: 
                - text: Add to cart
            - generic [ref=e318]:
              - heading [level=2] [ref=e319]: Rs. 359
              - paragraph [ref=e320]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e321] [cursor=pointer]:
                - generic [ref=e322]: 
                - text: Add to cart
          - list [ref=e324]:
            - listitem [ref=e325]:
              - link [ref=e326] [cursor=pointer]:
                - /url: /product_details/12
                - generic [ref=e327]: 
                - text: View Product
        - generic [ref=e329]:
          - generic [ref=e330]:
            - generic [ref=e331]:
              - img [ref=e332]
              - heading [level=2] [ref=e333]: Rs. 278
              - paragraph [ref=e334]: Frozen Tops For Kids
              - generic [ref=e335] [cursor=pointer]:
                - generic [ref=e336]: 
                - text: Add to cart
            - generic [ref=e337]:
              - heading [level=2] [ref=e338]: Rs. 278
              - paragraph [ref=e339]: Frozen Tops For Kids
              - generic [ref=e340] [cursor=pointer]:
                - generic [ref=e341]: 
                - text: Add to cart
          - list [ref=e343]:
            - listitem [ref=e344]:
              - link [ref=e345] [cursor=pointer]:
                - /url: /product_details/13
                - generic [ref=e346]: 
                - text: View Product
        - generic [ref=e348]:
          - generic [ref=e349]:
            - generic [ref=e350]:
              - img [ref=e351]
              - heading [level=2] [ref=e352]: Rs. 679
              - paragraph [ref=e353]: Full Sleeves Top Cherry - Pink
              - generic [ref=e354] [cursor=pointer]:
                - generic [ref=e355]: 
                - text: Add to cart
            - generic [ref=e356]:
              - heading [level=2] [ref=e357]: Rs. 679
              - paragraph [ref=e358]: Full Sleeves Top Cherry - Pink
              - generic [ref=e359] [cursor=pointer]:
                - generic [ref=e360]: 
                - text: Add to cart
          - list [ref=e362]:
            - listitem [ref=e363]:
              - link [ref=e364] [cursor=pointer]:
                - /url: /product_details/14
                - generic [ref=e365]: 
                - text: View Product
        - generic [ref=e367]:
          - generic [ref=e368]:
            - generic [ref=e369]:
              - img [ref=e370]
              - heading [level=2] [ref=e371]: Rs. 315
              - paragraph [ref=e372]: Printed Off Shoulder Top - White
              - generic [ref=e373] [cursor=pointer]:
                - generic [ref=e374]: 
                - text: Add to cart
            - generic [ref=e375]:
              - heading [level=2] [ref=e376]: Rs. 315
              - paragraph [ref=e377]: Printed Off Shoulder Top - White
              - generic [ref=e378] [cursor=pointer]:
                - generic [ref=e379]: 
                - text: Add to cart
          - list [ref=e381]:
            - listitem [ref=e382]:
              - link [ref=e383] [cursor=pointer]:
                - /url: /product_details/15
                - generic [ref=e384]: 
                - text: View Product
        - generic [ref=e386]:
          - generic [ref=e387]:
            - generic [ref=e388]:
              - img [ref=e389]
              - heading [level=2] [ref=e390]: Rs. 478
              - paragraph [ref=e391]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e392] [cursor=pointer]:
                - generic [ref=e393]: 
                - text: Add to cart
            - generic [ref=e394]:
              - heading [level=2] [ref=e395]: Rs. 478
              - paragraph [ref=e396]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e397] [cursor=pointer]:
                - generic [ref=e398]: 
                - text: Add to cart
          - list [ref=e400]:
            - listitem [ref=e401]:
              - link [ref=e402] [cursor=pointer]:
                - /url: /product_details/16
                - generic [ref=e403]: 
                - text: View Product
        - generic [ref=e405]:
          - generic [ref=e406]:
            - generic [ref=e407]:
              - img [ref=e408]
              - heading [level=2] [ref=e409]: Rs. 1200
              - paragraph [ref=e410]: Little Girls Mr. Panda Shirt
              - generic [ref=e411] [cursor=pointer]:
                - generic [ref=e412]: 
                - text: Add to cart
            - generic [ref=e413]:
              - heading [level=2] [ref=e414]: Rs. 1200
              - paragraph [ref=e415]: Little Girls Mr. Panda Shirt
              - generic [ref=e416] [cursor=pointer]:
                - generic [ref=e417]: 
                - text: Add to cart
          - list [ref=e419]:
            - listitem [ref=e420]:
              - link [ref=e421] [cursor=pointer]:
                - /url: /product_details/18
                - generic [ref=e422]: 
                - text: View Product
        - generic [ref=e424]:
          - generic [ref=e425]:
            - generic [ref=e426]:
              - img [ref=e427]
              - heading [level=2] [ref=e428]: Rs. 1050
              - paragraph [ref=e429]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e430] [cursor=pointer]:
                - generic [ref=e431]: 
                - text: Add to cart
            - generic [ref=e432]:
              - heading [level=2] [ref=e433]: Rs. 1050
              - paragraph [ref=e434]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e435] [cursor=pointer]:
                - generic [ref=e436]: 
                - text: Add to cart
          - list [ref=e438]:
            - listitem [ref=e439]:
              - link [ref=e440] [cursor=pointer]:
                - /url: /product_details/19
                - generic [ref=e441]: 
                - text: View Product
        - generic [ref=e443]:
          - generic [ref=e444]:
            - generic [ref=e445]:
              - img [ref=e446]
              - heading [level=2] [ref=e447]: Rs. 1190
              - paragraph [ref=e448]: Cotton Mull Embroidered Dress
              - generic [ref=e449] [cursor=pointer]:
                - generic [ref=e450]: 
                - text: Add to cart
            - generic [ref=e451]:
              - heading [level=2] [ref=e452]: Rs. 1190
              - paragraph [ref=e453]: Cotton Mull Embroidered Dress
              - generic [ref=e454] [cursor=pointer]:
                - generic [ref=e455]: 
                - text: Add to cart
          - list [ref=e457]:
            - listitem [ref=e458]:
              - link [ref=e459] [cursor=pointer]:
                - /url: /product_details/20
                - generic [ref=e460]: 
                - text: View Product
        - generic [ref=e462]:
          - generic [ref=e463]:
            - generic [ref=e464]:
              - img [ref=e465]
              - heading [level=2] [ref=e466]: Rs. 1530
              - paragraph [ref=e467]: Blue Cotton Indie Mickey Dress
              - generic [ref=e468] [cursor=pointer]:
                - generic [ref=e469]: 
                - text: Add to cart
            - generic [ref=e470]:
              - heading [level=2] [ref=e471]: Rs. 1530
              - paragraph [ref=e472]: Blue Cotton Indie Mickey Dress
              - generic [ref=e473] [cursor=pointer]:
                - generic [ref=e474]: 
                - text: Add to cart
          - list [ref=e476]:
            - listitem [ref=e477]:
              - link [ref=e478] [cursor=pointer]:
                - /url: /product_details/21
                - generic [ref=e479]: 
                - text: View Product
        - generic [ref=e481]:
          - generic [ref=e482]:
            - generic [ref=e483]:
              - img [ref=e484]
              - heading [level=2] [ref=e485]: Rs. 1600
              - paragraph [ref=e486]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e487] [cursor=pointer]:
                - generic [ref=e488]: 
                - text: Add to cart
            - generic [ref=e489]:
              - heading [level=2] [ref=e490]: Rs. 1600
              - paragraph [ref=e491]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e492] [cursor=pointer]:
                - generic [ref=e493]: 
                - text: Add to cart
          - list [ref=e495]:
            - listitem [ref=e496]:
              - link [ref=e497] [cursor=pointer]:
                - /url: /product_details/22
                - generic [ref=e498]: 
                - text: View Product
        - generic [ref=e500]:
          - generic [ref=e501]:
            - generic [ref=e502]:
              - img [ref=e503]
              - heading [level=2] [ref=e504]: Rs. 1100
              - paragraph [ref=e505]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e506] [cursor=pointer]:
                - generic [ref=e507]: 
                - text: Add to cart
            - generic [ref=e508]:
              - heading [level=2] [ref=e509]: Rs. 1100
              - paragraph [ref=e510]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e511] [cursor=pointer]:
                - generic [ref=e512]: 
                - text: Add to cart
          - list [ref=e514]:
            - listitem [ref=e515]:
              - link [ref=e516] [cursor=pointer]:
                - /url: /product_details/23
                - generic [ref=e517]: 
                - text: View Product
        - generic [ref=e519]:
          - generic [ref=e520]:
            - generic [ref=e521]:
              - img [ref=e522]
              - heading [level=2] [ref=e523]: Rs. 849
              - paragraph [ref=e524]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e525] [cursor=pointer]:
                - generic [ref=e526]: 
                - text: Add to cart
            - generic [ref=e527]:
              - heading [level=2] [ref=e528]: Rs. 849
              - paragraph [ref=e529]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e530] [cursor=pointer]:
                - generic [ref=e531]: 
                - text: Add to cart
          - list [ref=e533]:
            - listitem [ref=e534]:
              - link [ref=e535] [cursor=pointer]:
                - /url: /product_details/24
                - generic [ref=e536]: 
                - text: View Product
        - generic [ref=e538]:
          - generic [ref=e539]:
            - generic [ref=e540]:
              - img [ref=e541]
              - heading [level=2] [ref=e542]: Rs. 1299
              - paragraph [ref=e543]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e544] [cursor=pointer]:
                - generic [ref=e545]: 
                - text: Add to cart
            - generic [ref=e546]:
              - heading [level=2] [ref=e547]: Rs. 1299
              - paragraph [ref=e548]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e549] [cursor=pointer]:
                - generic [ref=e550]: 
                - text: Add to cart
          - list [ref=e552]:
            - listitem [ref=e553]:
              - link [ref=e554] [cursor=pointer]:
                - /url: /product_details/28
                - generic [ref=e555]: 
                - text: View Product
        - generic [ref=e557]:
          - generic [ref=e558]:
            - generic [ref=e559]:
              - img [ref=e560]
              - heading [level=2] [ref=e561]: Rs. 1000
              - paragraph [ref=e562]: Green Side Placket Detail T-Shirt
              - generic [ref=e563] [cursor=pointer]:
                - generic [ref=e564]: 
                - text: Add to cart
            - generic [ref=e565]:
              - heading [level=2] [ref=e566]: Rs. 1000
              - paragraph [ref=e567]: Green Side Placket Detail T-Shirt
              - generic [ref=e568] [cursor=pointer]:
                - generic [ref=e569]: 
                - text: Add to cart
          - list [ref=e571]:
            - listitem [ref=e572]:
              - link [ref=e573] [cursor=pointer]:
                - /url: /product_details/29
                - generic [ref=e574]: 
                - text: View Product
        - generic [ref=e576]:
          - generic [ref=e577]:
            - generic [ref=e578]:
              - img [ref=e579]
              - heading [level=2] [ref=e580]: Rs. 1500
              - paragraph [ref=e581]: Premium Polo T-Shirts
              - generic [ref=e582] [cursor=pointer]:
                - generic [ref=e583]: 
                - text: Add to cart
            - generic [ref=e584]:
              - heading [level=2] [ref=e585]: Rs. 1500
              - paragraph [ref=e586]: Premium Polo T-Shirts
              - generic [ref=e587] [cursor=pointer]:
                - generic [ref=e588]: 
                - text: Add to cart
          - list [ref=e590]:
            - listitem [ref=e591]:
              - link [ref=e592] [cursor=pointer]:
                - /url: /product_details/30
                - generic [ref=e593]: 
                - text: View Product
        - generic [ref=e595]:
          - generic [ref=e596]:
            - generic [ref=e597]:
              - img [ref=e598]
              - heading [level=2] [ref=e599]: Rs. 850
              - paragraph [ref=e600]: Pure Cotton Neon Green Tshirt
              - generic [ref=e601] [cursor=pointer]:
                - generic [ref=e602]: 
                - text: Add to cart
            - generic [ref=e603]:
              - heading [level=2] [ref=e604]: Rs. 850
              - paragraph [ref=e605]: Pure Cotton Neon Green Tshirt
              - generic [ref=e606] [cursor=pointer]:
                - generic [ref=e607]: 
                - text: Add to cart
          - list [ref=e609]:
            - listitem [ref=e610]:
              - link [ref=e611] [cursor=pointer]:
                - /url: /product_details/31
                - generic [ref=e612]: 
                - text: View Product
        - generic [ref=e614]:
          - generic [ref=e615]:
            - generic [ref=e616]:
              - img [ref=e617]
              - heading [level=2] [ref=e618]: Rs. 799
              - paragraph [ref=e619]: Soft Stretch Jeans
              - generic [ref=e620] [cursor=pointer]:
                - generic [ref=e621]: 
                - text: Add to cart
            - generic [ref=e622]:
              - heading [level=2] [ref=e623]: Rs. 799
              - paragraph [ref=e624]: Soft Stretch Jeans
              - generic [ref=e625] [cursor=pointer]:
                - generic [ref=e626]: 
                - text: Add to cart
          - list [ref=e628]:
            - listitem [ref=e629]:
              - link [ref=e630] [cursor=pointer]:
                - /url: /product_details/33
                - generic [ref=e631]: 
                - text: View Product
        - generic [ref=e633]:
          - generic [ref=e634]:
            - generic [ref=e635]:
              - img [ref=e636]
              - heading [level=2] [ref=e637]: Rs. 1200
              - paragraph [ref=e638]: Regular Fit Straight Jeans
              - generic [ref=e639] [cursor=pointer]:
                - generic [ref=e640]: 
                - text: Add to cart
            - generic [ref=e641]:
              - heading [level=2] [ref=e642]: Rs. 1200
              - paragraph [ref=e643]: Regular Fit Straight Jeans
              - generic [ref=e644] [cursor=pointer]:
                - generic [ref=e645]: 
                - text: Add to cart
          - list [ref=e647]:
            - listitem [ref=e648]:
              - link [ref=e649] [cursor=pointer]:
                - /url: /product_details/35
                - generic [ref=e650]: 
                - text: View Product
        - generic [ref=e652]:
          - generic [ref=e653]:
            - generic [ref=e654]:
              - img [ref=e655]
              - heading [level=2] [ref=e656]: Rs. 1400
              - paragraph [ref=e657]: Grunt Blue Slim Fit Jeans
              - generic [ref=e658] [cursor=pointer]:
                - generic [ref=e659]: 
                - text: Add to cart
            - generic [ref=e660]:
              - heading [level=2] [ref=e661]: Rs. 1400
              - paragraph [ref=e662]: Grunt Blue Slim Fit Jeans
              - generic [ref=e663] [cursor=pointer]:
                - generic [ref=e664]: 
                - text: Add to cart
          - list [ref=e666]:
            - listitem [ref=e667]:
              - link [ref=e668] [cursor=pointer]:
                - /url: /product_details/37
                - generic [ref=e669]: 
                - text: View Product
        - generic [ref=e671]:
          - generic [ref=e672]:
            - generic [ref=e673]:
              - img [ref=e674]
              - heading [level=2] [ref=e675]: Rs. 2300
              - paragraph [ref=e676]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e677] [cursor=pointer]:
                - generic [ref=e678]: 
                - text: Add to cart
            - generic [ref=e679]:
              - heading [level=2] [ref=e680]: Rs. 2300
              - paragraph [ref=e681]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e682] [cursor=pointer]:
                - generic [ref=e683]: 
                - text: Add to cart
          - list [ref=e685]:
            - listitem [ref=e686]:
              - link [ref=e687] [cursor=pointer]:
                - /url: /product_details/38
                - generic [ref=e688]: 
                - text: View Product
        - generic [ref=e690]:
          - generic [ref=e691]:
            - generic [ref=e692]:
              - img [ref=e693]
              - heading [level=2] [ref=e694]: Rs. 3000
              - paragraph [ref=e695]: Cotton Silk Hand Block Print Saree
              - generic [ref=e696] [cursor=pointer]:
                - generic [ref=e697]: 
                - text: Add to cart
            - generic [ref=e698]:
              - heading [level=2] [ref=e699]: Rs. 3000
              - paragraph [ref=e700]: Cotton Silk Hand Block Print Saree
              - generic [ref=e701] [cursor=pointer]:
                - generic [ref=e702]: 
                - text: Add to cart
          - list [ref=e704]:
            - listitem [ref=e705]:
              - link [ref=e706] [cursor=pointer]:
                - /url: /product_details/39
                - generic [ref=e707]: 
                - text: View Product
        - generic [ref=e709]:
          - generic [ref=e710]:
            - generic [ref=e711]:
              - img [ref=e712]
              - heading [level=2] [ref=e713]: Rs. 3500
              - paragraph [ref=e714]: Rust Red Linen Saree
              - generic [ref=e715] [cursor=pointer]:
                - generic [ref=e716]: 
                - text: Add to cart
            - generic [ref=e717]:
              - heading [level=2] [ref=e718]: Rs. 3500
              - paragraph [ref=e719]: Rust Red Linen Saree
              - generic [ref=e720] [cursor=pointer]:
                - generic [ref=e721]: 
                - text: Add to cart
          - list [ref=e723]:
            - listitem [ref=e724]:
              - link [ref=e725] [cursor=pointer]:
                - /url: /product_details/40
                - generic [ref=e726]: 
                - text: View Product
        - generic [ref=e728]:
          - generic [ref=e729]:
            - generic [ref=e730]:
              - img [ref=e731]
              - heading [level=2] [ref=e732]: Rs. 5000
              - paragraph [ref=e733]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e734] [cursor=pointer]:
                - generic [ref=e735]: 
                - text: Add to cart
            - generic [ref=e736]:
              - heading [level=2] [ref=e737]: Rs. 5000
              - paragraph [ref=e738]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e739] [cursor=pointer]:
                - generic [ref=e740]: 
                - text: Add to cart
          - list [ref=e742]:
            - listitem [ref=e743]:
              - link [ref=e744] [cursor=pointer]:
                - /url: /product_details/41
                - generic [ref=e745]: 
                - text: View Product
        - generic [ref=e747]:
          - generic [ref=e748]:
            - generic [ref=e749]:
              - img [ref=e750]
              - heading [level=2] [ref=e751]: Rs. 1400
              - paragraph [ref=e752]: Lace Top For Women
              - generic [ref=e753] [cursor=pointer]:
                - generic [ref=e754]: 
                - text: Add to cart
            - generic [ref=e755]:
              - heading [level=2] [ref=e756]: Rs. 1400
              - paragraph [ref=e757]: Lace Top For Women
              - generic [ref=e758] [cursor=pointer]:
                - generic [ref=e759]: 
                - text: Add to cart
          - list [ref=e761]:
            - listitem [ref=e762]:
              - link [ref=e763] [cursor=pointer]:
                - /url: /product_details/42
                - generic [ref=e764]: 
                - text: View Product
        - generic [ref=e766]:
          - generic [ref=e767]:
            - generic [ref=e768]:
              - img [ref=e769]
              - heading [level=2] [ref=e770]: Rs. 1389
              - paragraph [ref=e771]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e772] [cursor=pointer]:
                - generic [ref=e773]: 
                - text: Add to cart
            - generic [ref=e774]:
              - heading [level=2] [ref=e775]: Rs. 1389
              - paragraph [ref=e776]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e777] [cursor=pointer]:
                - generic [ref=e778]: 
                - text: Add to cart
          - list [ref=e780]:
            - listitem [ref=e781]:
              - link [ref=e782] [cursor=pointer]:
                - /url: /product_details/43
                - generic [ref=e783]: 
                - text: View Product
      - generic [ref=e784]:
        - heading [level=2] [ref=e785]: recommended items
        - generic [ref=e786]:
          - generic [ref=e787]:
            - generic [ref=e791]:
              - img [ref=e792]
              - heading [level=2] [ref=e793]: Rs. 500
              - paragraph [ref=e794]: Blue Top
              - generic [ref=e795] [cursor=pointer]:
                - generic [ref=e796]: 
                - text: Add to cart
            - generic [ref=e800]:
              - img [ref=e801]
              - heading [level=2] [ref=e802]: Rs. 400
              - paragraph [ref=e803]: Men Tshirt
              - generic [ref=e804] [cursor=pointer]:
                - generic [ref=e805]: 
                - text: Add to cart
            - generic [ref=e809]:
              - img [ref=e810]
              - heading [level=2] [ref=e811]: Rs. 1000
              - paragraph [ref=e812]: Rs. 1000
              - generic [ref=e813] [cursor=pointer]:
                - generic [ref=e814]: 
                - text: Add to cart
            - text:   
          - link [ref=e815] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e816]: 
          - link [ref=e817] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e818]: 
  - insertion [ref=e820]
  - contentinfo [ref=e822]:
    - generic [ref=e827]:
      - heading [level=2] [ref=e828]: Subscription
      - generic [ref=e829]:
        - textbox [ref=e830]:
          - /placeholder: Your email address
        - button [ref=e831] [cursor=pointer]:
          - generic [ref=e832]: 
        - paragraph [ref=e833]: Get the most recent updates from our site and be updated your self...
    - generic [ref=e834]:
      - insertion [ref=e836]
      - paragraph [ref=e840]: Copyright © 2021 All rights reserved
  - text: 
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
  30 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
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
> 90 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
  91 |     await products.viewProductButton.click();
  92 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  93 |     await products.addquantityInput.fill('2');
  94 |     await products.viewProductAddToCart.click();
  95 | 
  96 | })
```
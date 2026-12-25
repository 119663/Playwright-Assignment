# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Add to cart from product details page
- Location: tests/ui/products.spec.ts:33:5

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
            - generic [ref=e76]: Men's T-shirts
            - img [ref=e78]
          - link [ref=e80] [cursor=pointer]:
            - generic [ref=e81]: Girl's Shirts
            - img [ref=e83]
          - link [ref=e85] [cursor=pointer]:
            - generic [ref=e86]: Kids' Dresses
            - img [ref=e88]
          - link [ref=e90] [cursor=pointer]:
            - generic [ref=e91]: Automation practice website
            - img [ref=e93]
          - link [ref=e95] [cursor=pointer]:
            - generic [ref=e96]: Men's Jeans
            - img [ref=e98]
          - link [ref=e100] [cursor=pointer]:
            - generic [ref=e101]: Software Testing tutorials
            - img [ref=e103]
          - link [ref=e105] [cursor=pointer]:
            - generic [ref=e106]: Women's Sarees
            - img [ref=e108]
          - link [ref=e110] [cursor=pointer]:
            - generic [ref=e111]: API testing tools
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
            - paragraph [ref=e152]: Blue Top
            - generic [ref=e153] [cursor=pointer]:
              - generic [ref=e154]: 
              - text: Add to cart
          - generic [ref=e155]:
            - heading [level=2] [ref=e156]: Rs. 500
            - paragraph [ref=e157]: Blue Top
            - generic [ref=e158] [cursor=pointer]:
              - generic [ref=e159]: 
              - text: Add to cart
        - list [ref=e161]:
          - listitem [ref=e162]:
            - link [ref=e163] [cursor=pointer]:
              - /url: /product_details/1
              - generic [ref=e164]: 
              - text: View Product
      - generic [ref=e166]:
        - generic [ref=e167]:
          - generic [ref=e168]:
            - img [ref=e169]
            - heading [level=2] [ref=e170]: Rs. 400
            - paragraph [ref=e171]:
              - text: Men
              - link [ref=e172] [cursor=pointer]:
                - /url: "#"
                - img [ref=e173]
                - text: Tshirt
            - generic [ref=e175] [cursor=pointer]:
              - generic [ref=e176]: 
              - text: Add to cart
          - generic [ref=e177]:
            - heading [level=2] [ref=e178]: Rs. 400
            - paragraph [ref=e179]: Men Tshirt
            - generic [ref=e180] [cursor=pointer]:
              - generic [ref=e181]: 
              - text: Add to cart
        - list [ref=e183]:
          - listitem [ref=e184]:
            - link [ref=e185] [cursor=pointer]:
              - /url: /product_details/2
              - generic [ref=e186]: 
              - text: View Product
      - generic [ref=e188]:
        - generic [ref=e189]:
          - generic [ref=e190]:
            - img [ref=e191]
            - heading [level=2] [ref=e192]: Rs. 1000
            - paragraph [ref=e193]:
              - text: Sleeveless
              - link [ref=e194] [cursor=pointer]:
                - /url: "#"
                - img [ref=e195]
                - text: Dress
              - link [ref=e197] [cursor=pointer]:
                - img [ref=e199]
                - text: Women's Clothing
            - generic [ref=e201] [cursor=pointer]:
              - generic [ref=e202]: 
              - text: Add to cart
          - generic [ref=e203]:
            - heading [level=2] [ref=e204]: Rs. 1000
            - paragraph [ref=e205]: Sleeveless Dress
            - generic [ref=e206] [cursor=pointer]:
              - generic [ref=e207]: 
              - text: Add to cart
        - list [ref=e209]:
          - listitem [ref=e210]:
            - link [ref=e211] [cursor=pointer]:
              - /url: /product_details/3
              - generic [ref=e212]: 
              - text: View Product
      - generic [ref=e214]:
        - generic [ref=e215]:
          - generic [ref=e216]:
            - img [ref=e217]
            - heading [level=2] [ref=e218]: Rs. 1500
            - paragraph [ref=e219]:
              - text: Stylish Dress
              - link [ref=e220] [cursor=pointer]:
                - img [ref=e222]
                - text: Women's Clothing
            - generic [ref=e224] [cursor=pointer]:
              - generic [ref=e225]: 
              - text: Add to cart
          - generic [ref=e226]:
            - heading [level=2] [ref=e227]: Rs. 1500
            - paragraph [ref=e228]: Stylish Dress
            - generic [ref=e229] [cursor=pointer]:
              - generic [ref=e230]: 
              - text: Add to cart
        - list [ref=e232]:
          - listitem [ref=e233]:
            - link [ref=e234] [cursor=pointer]:
              - /url: /product_details/4
              - generic [ref=e235]: 
              - text: View Product
      - generic [ref=e237]:
        - generic [ref=e238]:
          - generic [ref=e239]:
            - img [ref=e240]
            - heading [level=2] [ref=e241]: Rs. 600
            - paragraph [ref=e242]: Winter Top
            - generic [ref=e243] [cursor=pointer]:
              - generic [ref=e244]: 
              - text: Add to cart
          - generic [ref=e245]:
            - heading [level=2] [ref=e246]: Rs. 600
            - paragraph [ref=e247]: Winter Top
            - generic [ref=e248] [cursor=pointer]:
              - generic [ref=e249]: 
              - text: Add to cart
        - list [ref=e251]:
          - listitem [ref=e252]:
            - link [ref=e253] [cursor=pointer]:
              - /url: /product_details/5
              - generic [ref=e254]: 
              - text: View Product
      - generic [ref=e256]:
        - generic [ref=e257]:
          - generic [ref=e258]:
            - img [ref=e259]
            - heading [level=2] [ref=e260]: Rs. 400
            - paragraph [ref=e261]: Summer White Top
            - generic [ref=e262] [cursor=pointer]:
              - generic [ref=e263]: 
              - text: Add to cart
          - generic [ref=e264]:
            - heading [level=2] [ref=e265]: Rs. 400
            - paragraph [ref=e266]: Summer White Top
            - generic [ref=e267] [cursor=pointer]:
              - generic [ref=e268]: 
              - text: Add to cart
        - list [ref=e270]:
          - listitem [ref=e271]:
            - link [ref=e272] [cursor=pointer]:
              - /url: /product_details/6
              - generic [ref=e273]: 
              - text: View Product
      - generic [ref=e275]:
        - generic [ref=e276]:
          - generic [ref=e277]:
            - img [ref=e278]
            - heading [level=2] [ref=e279]: Rs. 1000
            - paragraph [ref=e280]:
              - text: Madame Top For Women
              - link [ref=e281] [cursor=pointer]:
                - img [ref=e283]
                - text: Women's Tops
            - generic [ref=e285] [cursor=pointer]:
              - generic [ref=e286]: 
              - text: Add to cart
          - generic [ref=e287]:
            - heading [level=2] [ref=e288]: Rs. 1000
            - paragraph [ref=e289]: Madame Top For Women
            - generic [ref=e290] [cursor=pointer]:
              - generic [ref=e291]: 
              - text: Add to cart
        - list [ref=e293]:
          - listitem [ref=e294]:
            - link [ref=e295] [cursor=pointer]:
              - /url: /product_details/7
              - generic [ref=e296]: 
              - text: View Product
      - generic [ref=e298]:
        - generic [ref=e299]:
          - generic [ref=e300]:
            - img [ref=e301]
            - heading [level=2] [ref=e302]: Rs. 700
            - paragraph [ref=e303]: Fancy Green Top
            - generic [ref=e304] [cursor=pointer]:
              - generic [ref=e305]: 
              - text: Add to cart
          - generic [ref=e306]:
            - heading [level=2] [ref=e307]: Rs. 700
            - paragraph [ref=e308]: Fancy Green Top
            - generic [ref=e309] [cursor=pointer]:
              - generic [ref=e310]: 
              - text: Add to cart
        - list [ref=e312]:
          - listitem [ref=e313]:
            - link [ref=e314] [cursor=pointer]:
              - /url: /product_details/8
              - generic [ref=e315]: 
              - text: View Product
      - generic [ref=e317]:
        - generic [ref=e318]:
          - generic [ref=e319]:
            - img [ref=e320]
            - heading [level=2] [ref=e321]: Rs. 499
            - paragraph [ref=e322]: Sleeves Printed Top - White
            - generic [ref=e323] [cursor=pointer]:
              - generic [ref=e324]: 
              - text: Add to cart
          - generic [ref=e325]:
            - heading [level=2] [ref=e326]: Rs. 499
            - paragraph [ref=e327]: Sleeves Printed Top - White
            - generic [ref=e328] [cursor=pointer]:
              - generic [ref=e329]: 
              - text: Add to cart
        - list [ref=e331]:
          - listitem [ref=e332]:
            - link [ref=e333] [cursor=pointer]:
              - /url: /product_details/11
              - generic [ref=e334]: 
              - text: View Product
      - generic [ref=e336]:
        - generic [ref=e337]:
          - generic [ref=e338]:
            - img [ref=e339]
            - heading [level=2] [ref=e340]: Rs. 359
            - paragraph [ref=e341]:
              - text: Half Sleeves Top Schiffli Detailing - Pink
              - link [ref=e342] [cursor=pointer]:
                - img [ref=e344]
                - text: Sleeved Tops
            - generic [ref=e346] [cursor=pointer]:
              - generic [ref=e347]: 
              - text: Add to cart
          - generic [ref=e348]:
            - heading [level=2] [ref=e349]: Rs. 359
            - paragraph [ref=e350]: Half Sleeves Top Schiffli Detailing - Pink
            - generic [ref=e351] [cursor=pointer]:
              - generic [ref=e352]: 
              - text: Add to cart
        - list [ref=e354]:
          - listitem [ref=e355]:
            - link [ref=e356] [cursor=pointer]:
              - /url: /product_details/12
              - generic [ref=e357]: 
              - text: View Product
      - generic [ref=e359]:
        - generic [ref=e360]:
          - generic [ref=e361]:
            - img [ref=e362]
            - heading [level=2] [ref=e363]: Rs. 278
            - paragraph [ref=e364]: Frozen Tops For Kids
            - generic [ref=e365] [cursor=pointer]:
              - generic [ref=e366]: 
              - text: Add to cart
          - generic [ref=e367]:
            - heading [level=2] [ref=e368]: Rs. 278
            - paragraph [ref=e369]: Frozen Tops For Kids
            - generic [ref=e370] [cursor=pointer]:
              - generic [ref=e371]: 
              - text: Add to cart
        - list [ref=e373]:
          - listitem [ref=e374]:
            - link [ref=e375] [cursor=pointer]:
              - /url: /product_details/13
              - generic [ref=e376]: 
              - text: View Product
      - generic [ref=e378]:
        - generic [ref=e379]:
          - generic [ref=e380]:
            - img [ref=e381]
            - heading [level=2] [ref=e382]: Rs. 679
            - paragraph [ref=e383]:
              - text: Full Sleeves Top Cherry - Pink
              - link [ref=e384] [cursor=pointer]:
                - img [ref=e386]
                - text: Sleeved Tops
            - generic [ref=e388] [cursor=pointer]:
              - generic [ref=e389]: 
              - text: Add to cart
          - generic [ref=e390]:
            - heading [level=2] [ref=e391]: Rs. 679
            - paragraph [ref=e392]: Full Sleeves Top Cherry - Pink
            - generic [ref=e393] [cursor=pointer]:
              - generic [ref=e394]: 
              - text: Add to cart
        - list [ref=e396]:
          - listitem [ref=e397]:
            - link [ref=e398] [cursor=pointer]:
              - /url: /product_details/14
              - generic [ref=e399]: 
              - text: View Product
      - generic [ref=e401]:
        - generic [ref=e402]:
          - generic [ref=e403]:
            - img [ref=e404]
            - heading [level=2] [ref=e405]: Rs. 315
            - paragraph [ref=e406]: Printed Off Shoulder Top - White
            - generic [ref=e407] [cursor=pointer]:
              - generic [ref=e408]: 
              - text: Add to cart
          - generic [ref=e409]:
            - heading [level=2] [ref=e410]: Rs. 315
            - paragraph [ref=e411]: Printed Off Shoulder Top - White
            - generic [ref=e412] [cursor=pointer]:
              - generic [ref=e413]: 
              - text: Add to cart
        - list [ref=e415]:
          - listitem [ref=e416]:
            - link [ref=e417] [cursor=pointer]:
              - /url: /product_details/15
              - generic [ref=e418]: 
              - text: View Product
      - generic [ref=e420]:
        - generic [ref=e421]:
          - generic [ref=e422]:
            - img [ref=e423]
            - heading [level=2] [ref=e424]: Rs. 478
            - paragraph [ref=e425]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e426] [cursor=pointer]:
              - generic [ref=e427]: 
              - text: Add to cart
          - generic [ref=e428]:
            - heading [level=2] [ref=e429]: Rs. 478
            - paragraph [ref=e430]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e431] [cursor=pointer]:
              - generic [ref=e432]: 
              - text: Add to cart
        - list [ref=e434]:
          - listitem [ref=e435]:
            - link [ref=e436] [cursor=pointer]:
              - /url: /product_details/16
              - generic [ref=e437]: 
              - text: View Product
      - generic [ref=e439]:
        - generic [ref=e440]:
          - generic [ref=e441]:
            - img [ref=e442]
            - heading [level=2] [ref=e443]: Rs. 1200
            - paragraph [ref=e444]:
              - text: Little Girls Mr. Panda Shirt
              - link [ref=e445] [cursor=pointer]:
                - img [ref=e447]
                - text: Girl's Shirts
            - generic [ref=e449] [cursor=pointer]:
              - generic [ref=e450]: 
              - text: Add to cart
          - generic [ref=e451]:
            - heading [level=2] [ref=e452]: Rs. 1200
            - paragraph [ref=e453]: Little Girls Mr. Panda Shirt
            - generic [ref=e454] [cursor=pointer]:
              - generic [ref=e455]: 
              - text: Add to cart
        - list [ref=e457]:
          - listitem [ref=e458]:
            - link [ref=e459] [cursor=pointer]:
              - /url: /product_details/18
              - generic [ref=e460]: 
              - text: View Product
      - generic [ref=e462]:
        - generic [ref=e463]:
          - generic [ref=e464]:
            - img [ref=e465]
            - heading [level=2] [ref=e466]: Rs. 1050
            - paragraph [ref=e467]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e468] [cursor=pointer]:
              - generic [ref=e469]: 
              - text: Add to cart
          - generic [ref=e470]:
            - heading [level=2] [ref=e471]: Rs. 1050
            - paragraph [ref=e472]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e473] [cursor=pointer]:
              - generic [ref=e474]: 
              - text: Add to cart
        - list [ref=e476]:
          - listitem [ref=e477]:
            - link [ref=e478] [cursor=pointer]:
              - /url: /product_details/19
              - generic [ref=e479]: 
              - text: View Product
      - generic [ref=e481]:
        - generic [ref=e482]:
          - generic [ref=e483]:
            - img [ref=e484]
            - heading [level=2] [ref=e485]: Rs. 1190
            - paragraph [ref=e486]: Cotton Mull Embroidered Dress
            - generic [ref=e487] [cursor=pointer]:
              - generic [ref=e488]: 
              - text: Add to cart
          - generic [ref=e489]:
            - heading [level=2] [ref=e490]: Rs. 1190
            - paragraph [ref=e491]: Cotton Mull Embroidered Dress
            - generic [ref=e492] [cursor=pointer]:
              - generic [ref=e493]: 
              - text: Add to cart
        - list [ref=e495]:
          - listitem [ref=e496]:
            - link [ref=e497] [cursor=pointer]:
              - /url: /product_details/20
              - generic [ref=e498]: 
              - text: View Product
      - generic [ref=e500]:
        - generic [ref=e501]:
          - generic [ref=e502]:
            - img [ref=e503]
            - heading [level=2] [ref=e504]: Rs. 1530
            - paragraph [ref=e505]: Blue Cotton Indie Mickey Dress
            - generic [ref=e506] [cursor=pointer]:
              - generic [ref=e507]: 
              - text: Add to cart
          - generic [ref=e508]:
            - heading [level=2] [ref=e509]: Rs. 1530
            - paragraph [ref=e510]: Blue Cotton Indie Mickey Dress
            - generic [ref=e511] [cursor=pointer]:
              - generic [ref=e512]: 
              - text: Add to cart
        - list [ref=e514]:
          - listitem [ref=e515]:
            - link [ref=e516] [cursor=pointer]:
              - /url: /product_details/21
              - generic [ref=e517]: 
              - text: View Product
      - generic [ref=e519]:
        - generic [ref=e520]:
          - generic [ref=e521]:
            - img [ref=e522]
            - heading [level=2] [ref=e523]: Rs. 1600
            - paragraph [ref=e524]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e525] [cursor=pointer]:
              - generic [ref=e526]: 
              - text: Add to cart
          - generic [ref=e527]:
            - heading [level=2] [ref=e528]: Rs. 1600
            - paragraph [ref=e529]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e530] [cursor=pointer]:
              - generic [ref=e531]: 
              - text: Add to cart
        - list [ref=e533]:
          - listitem [ref=e534]:
            - link [ref=e535] [cursor=pointer]:
              - /url: /product_details/22
              - generic [ref=e536]: 
              - text: View Product
      - generic [ref=e538]:
        - generic [ref=e539]:
          - generic [ref=e540]:
            - img [ref=e541]
            - heading [level=2] [ref=e542]: Rs. 1100
            - paragraph [ref=e543]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e544] [cursor=pointer]:
              - generic [ref=e545]: 
              - text: Add to cart
          - generic [ref=e546]:
            - heading [level=2] [ref=e547]: Rs. 1100
            - paragraph [ref=e548]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e549] [cursor=pointer]:
              - generic [ref=e550]: 
              - text: Add to cart
        - list [ref=e552]:
          - listitem [ref=e553]:
            - link [ref=e554] [cursor=pointer]:
              - /url: /product_details/23
              - generic [ref=e555]: 
              - text: View Product
      - generic [ref=e557]:
        - generic [ref=e558]:
          - generic [ref=e559]:
            - img [ref=e560]
            - heading [level=2] [ref=e561]: Rs. 849
            - paragraph [ref=e562]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e563] [cursor=pointer]:
              - generic [ref=e564]: 
              - text: Add to cart
          - generic [ref=e565]:
            - heading [level=2] [ref=e566]: Rs. 849
            - paragraph [ref=e567]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e568] [cursor=pointer]:
              - generic [ref=e569]: 
              - text: Add to cart
        - list [ref=e571]:
          - listitem [ref=e572]:
            - link [ref=e573] [cursor=pointer]:
              - /url: /product_details/24
              - generic [ref=e574]: 
              - text: View Product
      - generic [ref=e576]:
        - generic [ref=e577]:
          - generic [ref=e578]:
            - img [ref=e579]
            - heading [level=2] [ref=e580]: Rs. 1299
            - paragraph [ref=e581]:
              - text: Pure Cotton V-Neck
              - link [ref=e582] [cursor=pointer]:
                - /url: "#"
                - img [ref=e583]
                - text: T-Shirt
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
> 41 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
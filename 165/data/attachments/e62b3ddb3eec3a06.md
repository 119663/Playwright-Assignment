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
            - generic [ref=e76]: Product Catalog
            - img [ref=e78]
          - link [ref=e80] [cursor=pointer]:
            - generic [ref=e81]: Kid's Shirts
            - img [ref=e83]
          - link [ref=e85] [cursor=pointer]:
            - generic [ref=e86]: Automation Practice Website
            - img [ref=e88]
          - link [ref=e90] [cursor=pointer]:
            - generic [ref=e91]: Kids' Dresses
            - img [ref=e93]
          - link [ref=e95] [cursor=pointer]:
            - generic [ref=e96]: Software Testing Tutorials
            - img [ref=e98]
          - link [ref=e100] [cursor=pointer]:
            - generic [ref=e101]: Silk Sarees
            - img [ref=e103]
          - link [ref=e105] [cursor=pointer]:
            - generic [ref=e106]: API Testing Tools
            - img [ref=e108]
          - link [ref=e110] [cursor=pointer]:
            - generic [ref=e111]: Denim Jeans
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
              - link [ref=e175] [cursor=pointer]:
                - img [ref=e177]
                - text: Men's T-Shirts
            - generic [ref=e179] [cursor=pointer]:
              - generic [ref=e180]: 
              - text: Add to cart
          - generic [ref=e181]:
            - heading [level=2] [ref=e182]: Rs. 400
            - paragraph [ref=e183]: Men Tshirt
            - generic [ref=e184] [cursor=pointer]:
              - generic [ref=e185]: 
              - text: Add to cart
        - list [ref=e187]:
          - listitem [ref=e188]:
            - link [ref=e189] [cursor=pointer]:
              - /url: /product_details/2
              - generic [ref=e190]: 
              - text: View Product
      - generic [ref=e192]:
        - generic [ref=e193]:
          - generic [ref=e194]:
            - img [ref=e195]
            - heading [level=2] [ref=e196]: Rs. 1000
            - paragraph [ref=e197]:
              - text: Sleeveless
              - link [ref=e198] [cursor=pointer]:
                - /url: "#"
                - img [ref=e199]
                - text: Dress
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
            - paragraph [ref=e280]: Madame Top For Women
            - generic [ref=e281] [cursor=pointer]:
              - generic [ref=e282]: 
              - text: Add to cart
          - generic [ref=e283]:
            - heading [level=2] [ref=e284]: Rs. 1000
            - paragraph [ref=e285]: Madame Top For Women
            - generic [ref=e286] [cursor=pointer]:
              - generic [ref=e287]: 
              - text: Add to cart
        - list [ref=e289]:
          - listitem [ref=e290]:
            - link [ref=e291] [cursor=pointer]:
              - /url: /product_details/7
              - generic [ref=e292]: 
              - text: View Product
      - generic [ref=e294]:
        - generic [ref=e295]:
          - generic [ref=e296]:
            - img [ref=e297]
            - heading [level=2] [ref=e298]: Rs. 700
            - paragraph [ref=e299]: Fancy Green Top
            - generic [ref=e300] [cursor=pointer]:
              - generic [ref=e301]: 
              - text: Add to cart
          - generic [ref=e302]:
            - heading [level=2] [ref=e303]: Rs. 700
            - paragraph [ref=e304]: Fancy Green Top
            - generic [ref=e305] [cursor=pointer]:
              - generic [ref=e306]: 
              - text: Add to cart
        - list [ref=e308]:
          - listitem [ref=e309]:
            - link [ref=e310] [cursor=pointer]:
              - /url: /product_details/8
              - generic [ref=e311]: 
              - text: View Product
      - generic [ref=e313]:
        - generic [ref=e314]:
          - generic [ref=e315]:
            - img [ref=e316]
            - heading [level=2] [ref=e317]: Rs. 499
            - paragraph [ref=e318]:
              - text: Sleeves Printed Top - White
              - link [ref=e319] [cursor=pointer]:
                - img [ref=e321]
                - text: Sleeved Tops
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
            - paragraph [ref=e444]: Little Girls Mr. Panda Shirt
            - generic [ref=e445] [cursor=pointer]:
              - generic [ref=e446]: 
              - text: Add to cart
          - generic [ref=e447]:
            - heading [level=2] [ref=e448]: Rs. 1200
            - paragraph [ref=e449]: Little Girls Mr. Panda Shirt
            - generic [ref=e450] [cursor=pointer]:
              - generic [ref=e451]: 
              - text: Add to cart
        - list [ref=e453]:
          - listitem [ref=e454]:
            - link [ref=e455] [cursor=pointer]:
              - /url: /product_details/18
              - generic [ref=e456]: 
              - text: View Product
      - generic [ref=e458]:
        - generic [ref=e459]:
          - generic [ref=e460]:
            - img [ref=e461]
            - heading [level=2] [ref=e462]: Rs. 1050
            - paragraph [ref=e463]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e464] [cursor=pointer]:
              - generic [ref=e465]: 
              - text: Add to cart
          - generic [ref=e466]:
            - heading [level=2] [ref=e467]: Rs. 1050
            - paragraph [ref=e468]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e469] [cursor=pointer]:
              - generic [ref=e470]: 
              - text: Add to cart
        - list [ref=e472]:
          - listitem [ref=e473]:
            - link [ref=e474] [cursor=pointer]:
              - /url: /product_details/19
              - generic [ref=e475]: 
              - text: View Product
      - generic [ref=e477]:
        - generic [ref=e478]:
          - generic [ref=e479]:
            - img [ref=e480]
            - heading [level=2] [ref=e481]: Rs. 1190
            - paragraph [ref=e482]:
              - text: Cotton Mull Embroidered Dress
              - link [ref=e483] [cursor=pointer]:
                - img [ref=e485]
                - text: Women's Clothing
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
            - paragraph [ref=e524]:
              - text: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - link [ref=e525] [cursor=pointer]:
                - img [ref=e527]
                - text: Women's Clothing
            - generic [ref=e529] [cursor=pointer]:
              - generic [ref=e530]: 
              - text: Add to cart
          - generic [ref=e531]:
            - heading [level=2] [ref=e532]: Rs. 1600
            - paragraph [ref=e533]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e534] [cursor=pointer]:
              - generic [ref=e535]: 
              - text: Add to cart
        - list [ref=e537]:
          - listitem [ref=e538]:
            - link [ref=e539] [cursor=pointer]:
              - /url: /product_details/22
              - generic [ref=e540]: 
              - text: View Product
      - generic [ref=e542]:
        - generic [ref=e543]:
          - generic [ref=e544]:
            - img [ref=e545]
            - heading [level=2] [ref=e546]: Rs. 1100
            - paragraph [ref=e547]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e548] [cursor=pointer]:
              - generic [ref=e549]: 
              - text: Add to cart
          - generic [ref=e550]:
            - heading [level=2] [ref=e551]: Rs. 1100
            - paragraph [ref=e552]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e553] [cursor=pointer]:
              - generic [ref=e554]: 
              - text: Add to cart
        - list [ref=e556]:
          - listitem [ref=e557]:
            - link [ref=e558] [cursor=pointer]:
              - /url: /product_details/23
              - generic [ref=e559]: 
              - text: View Product
      - generic [ref=e561]:
        - generic [ref=e562]:
          - generic [ref=e563]:
            - img [ref=e564]
            - heading [level=2] [ref=e565]: Rs. 849
            - paragraph [ref=e566]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e567] [cursor=pointer]:
              - generic [ref=e568]: 
              - text: Add to cart
          - generic [ref=e569]:
            - heading [level=2] [ref=e570]: Rs. 849
            - paragraph [ref=e571]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e572] [cursor=pointer]:
              - generic [ref=e573]: 
              - text: Add to cart
        - list [ref=e575]:
          - listitem [ref=e576]:
            - link [ref=e577] [cursor=pointer]:
              - /url: /product_details/24
              - generic [ref=e578]: 
              - text: View Product
      - generic [ref=e580]:
        - generic [ref=e581]:
          - generic [ref=e582]:
            - img [ref=e583]
            - heading [level=2] [ref=e584]: Rs. 1299
            - paragraph [ref=e585]:
              - text: Pure Cotton V-Neck
              - link [ref=e586] [cursor=pointer]:
                - /url: "#"
                - img [ref=e587]
                - text: T-Shirt
              - link [ref=e589] [cursor=pointer]:
                - img [ref=e591]
                - text: Men's T-Shirts
            - generic [ref=e593] [cursor=pointer]:
              - generic [ref=e594]: 
              - text: Add to cart
          - generic [ref=e595]:
            - heading [level=2] [ref=e596]: Rs. 1299
            - paragraph [ref=e597]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e598] [cursor=pointer]:
              - generic [ref=e599]: 
              - text: Add to cart
        - list [ref=e601]:
          - listitem [ref=e602]:
            - link [ref=e603] [cursor=pointer]:
              - /url: /product_details/28
              - generic [ref=e604]: 
              - text: View Product
      - generic [ref=e606]:
        - generic [ref=e607]:
          - generic [ref=e608]:
            - img [ref=e609]
            - heading [level=2] [ref=e610]: Rs. 1000
            - paragraph [ref=e611]: Green Side Placket Detail T-Shirt
            - generic [ref=e612] [cursor=pointer]:
              - generic [ref=e613]: 
              - text: Add to cart
          - generic [ref=e614]:
            - heading [level=2] [ref=e615]: Rs. 1000
            - paragraph [ref=e616]: Green Side Placket Detail T-Shirt
            - generic [ref=e617] [cursor=pointer]:
              - generic [ref=e618]: 
              - text: Add to cart
        - list [ref=e620]:
          - listitem [ref=e621]:
            - link [ref=e622] [cursor=pointer]:
              - /url: /product_details/29
              - generic [ref=e623]: 
              - text: View Product
      - generic [ref=e625]:
        - generic [ref=e626]:
          - generic [ref=e627]:
            - img [ref=e628]
            - heading [level=2] [ref=e629]: Rs. 1500
            - paragraph [ref=e630]:
              - text: Premium Polo T-Shirts
              - link [ref=e631] [cursor=pointer]:
                - img [ref=e633]
                - text: Men's T-Shirts
            - generic [ref=e635] [cursor=pointer]:
              - generic [ref=e636]: 
              - text: Add to cart
          - generic [ref=e637]:
            - heading [level=2] [ref=e638]: Rs. 1500
            - paragraph [ref=e639]: Premium Polo T-Shirts
            - generic [ref=e640] [cursor=pointer]:
              - generic [ref=e641]: 
              - text: Add to cart
        - list [ref=e643]:
          - listitem [ref=e644]:
            - link [ref=e645] [cursor=pointer]:
              - /url: /product_details/30
              - generic [ref=e646]: 
              - text: View Product
      - generic [ref=e648]:
        - generic [ref=e649]:
          - generic [ref=e650]:
            - img [ref=e651]
            - heading [level=2] [ref=e652]: Rs. 850
            - paragraph [ref=e653]: Pure Cotton Neon Green Tshirt
            - generic [ref=e654] [cursor=pointer]:
              - generic [ref=e655]: 
              - text: Add to cart
          - generic [ref=e656]:
            - heading [level=2] [ref=e657]: Rs. 850
            - paragraph [ref=e658]: Pure Cotton Neon Green Tshirt
            - generic [ref=e659] [cursor=pointer]:
              - generic [ref=e660]: 
              - text: Add to cart
        - list [ref=e662]:
          - listitem [ref=e663]:
            - link [ref=e664] [cursor=pointer]:
              - /url: /product_details/31
              - generic [ref=e665]: 
              - text: View Product
      - generic [ref=e667]:
        - generic [ref=e668]:
          - generic [ref=e669]:
            - img [ref=e670]
            - heading [level=2] [ref=e671]: Rs. 799
            - paragraph [ref=e672]: Soft Stretch Jeans
            - generic [ref=e673] [cursor=pointer]:
              - generic [ref=e674]: 
              - text: Add to cart
          - generic [ref=e675]:
            - heading [level=2] [ref=e676]: Rs. 799
            - paragraph [ref=e677]: Soft Stretch Jeans
            - generic [ref=e678] [cursor=pointer]:
              - generic [ref=e679]: 
              - text: Add to cart
        - list [ref=e681]:
          - listitem [ref=e682]:
            - link [ref=e683] [cursor=pointer]:
              - /url: /product_details/33
              - generic [ref=e684]: 
              - text: View Product
      - generic [ref=e686]:
        - generic [ref=e687]:
          - generic [ref=e688]:
            - img [ref=e689]
            - heading [level=2] [ref=e690]: Rs. 1200
            - paragraph [ref=e691]: Regular Fit Straight Jeans
            - generic [ref=e692] [cursor=pointer]:
              - generic [ref=e693]: 
              - text: Add to cart
          - generic [ref=e694]:
            - heading [level=2] [ref=e695]: Rs. 1200
            - paragraph [ref=e696]: Regular Fit Straight Jeans
            - generic [ref=e697] [cursor=pointer]:
              - generic [ref=e698]: 
              - text: Add to cart
        - list [ref=e700]:
          - listitem [ref=e701]:
            - link [ref=e702] [cursor=pointer]:
              - /url: /product_details/35
              - generic [ref=e703]: 
              - text: View Product
      - generic [ref=e705]:
        - generic [ref=e706]:
          - generic [ref=e707]:
            - img [ref=e708]
            - heading [level=2] [ref=e709]: Rs. 1400
            - paragraph [ref=e710]: Grunt Blue Slim Fit Jeans
            - generic [ref=e711] [cursor=pointer]:
              - generic [ref=e712]: 
              - text: Add to cart
          - generic [ref=e713]:
            - heading [level=2] [ref=e714]: Rs. 1400
            - paragraph [ref=e715]: Grunt Blue Slim Fit Jeans
            - generic [ref=e716] [cursor=pointer]:
              - generic [ref=e717]: 
              - text: Add to cart
        - list [ref=e719]:
          - listitem [ref=e720]:
            - link [ref=e721] [cursor=pointer]:
              - /url: /product_details/37
              - generic [ref=e722]: 
              - text: View Product
      - generic [ref=e724]:
        - generic [ref=e725]:
          - generic [ref=e726]:
            - img [ref=e727]
            - heading [level=2] [ref=e728]: Rs. 2300
            - paragraph [ref=e729]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e730] [cursor=pointer]:
              - generic [ref=e731]: 
              - text: Add to cart
          - generic [ref=e732]:
            - heading [level=2] [ref=e733]: Rs. 2300
            - paragraph [ref=e734]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e735] [cursor=pointer]:
              - generic [ref=e736]: 
              - text: Add to cart
        - list [ref=e738]:
          - listitem [ref=e739]:
            - link [ref=e740] [cursor=pointer]:
              - /url: /product_details/38
              - generic [ref=e741]: 
              - text: View Product
      - generic [ref=e743]:
        - generic [ref=e744]:
          - generic [ref=e745]:
            - img [ref=e746]
            - heading [level=2] [ref=e747]: Rs. 3000
            - paragraph [ref=e748]: Cotton Silk Hand Block Print Saree
            - generic [ref=e749] [cursor=pointer]:
              - generic [ref=e750]: 
              - text: Add to cart
          - generic [ref=e751]:
            - heading [level=2] [ref=e752]: Rs. 3000
            - paragraph [ref=e753]: Cotton Silk Hand Block Print Saree
            - generic [ref=e754] [cursor=pointer]:
              - generic [ref=e755]: 
              - text: Add to cart
        - list [ref=e757]:
          - listitem [ref=e758]:
            - link [ref=e759] [cursor=pointer]:
              - /url: /product_details/39
              - generic [ref=e760]: 
              - text: View Product
      - generic [ref=e762]:
        - generic [ref=e763]:
          - generic [ref=e764]:
            - img [ref=e765]
            - heading [level=2] [ref=e766]: Rs. 3500
            - paragraph [ref=e767]: Rust Red Linen Saree
            - generic [ref=e768] [cursor=pointer]:
              - generic [ref=e769]: 
              - text: Add to cart
          - generic [ref=e770]:
            - heading [level=2] [ref=e771]: Rs. 3500
            - paragraph [ref=e772]: Rust Red Linen Saree
            - generic [ref=e773] [cursor=pointer]:
              - generic [ref=e774]: 
              - text: Add to cart
        - list [ref=e776]:
          - listitem [ref=e777]:
            - link [ref=e778] [cursor=pointer]:
              - /url: /product_details/40
              - generic [ref=e779]: 
              - text: View Product
      - generic [ref=e781]:
        - generic [ref=e782]:
          - generic [ref=e783]:
            - img [ref=e784]
            - heading [level=2] [ref=e785]: Rs. 5000
            - paragraph [ref=e786]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e787] [cursor=pointer]:
              - generic [ref=e788]: 
              - text: Add to cart
          - generic [ref=e789]:
            - heading [level=2] [ref=e790]: Rs. 5000
            - paragraph [ref=e791]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e792] [cursor=pointer]:
              - generic [ref=e793]: 
              - text: Add to cart
        - list [ref=e795]:
          - listitem [ref=e796]:
            - link [ref=e797] [cursor=pointer]:
              - /url: /product_details/41
              - generic [ref=e798]: 
              - text: View Product
      - generic [ref=e800]:
        - generic [ref=e801]:
          - generic [ref=e802]:
            - img [ref=e803]
            - heading [level=2] [ref=e804]: Rs. 1400
            - paragraph [ref=e805]: Lace Top For Women
            - generic [ref=e806] [cursor=pointer]:
              - generic [ref=e807]: 
              - text: Add to cart
          - generic [ref=e808]:
            - heading [level=2] [ref=e809]: Rs. 1400
            - paragraph [ref=e810]: Lace Top For Women
            - generic [ref=e811] [cursor=pointer]:
              - generic [ref=e812]: 
              - text: Add to cart
        - list [ref=e814]:
          - listitem [ref=e815]:
            - link [ref=e816] [cursor=pointer]:
              - /url: /product_details/42
              - generic [ref=e817]: 
              - text: View Product
      - generic [ref=e819]:
        - generic [ref=e820]:
          - generic [ref=e821]:
            - img [ref=e822]
            - heading [level=2] [ref=e823]: Rs. 1389
            - paragraph [ref=e824]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e825] [cursor=pointer]:
              - generic [ref=e826]: 
              - text: Add to cart
          - generic [ref=e827]:
            - heading [level=2] [ref=e828]: Rs. 1389
            - paragraph [ref=e829]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e830] [cursor=pointer]:
              - generic [ref=e831]: 
              - text: Add to cart
        - list [ref=e833]:
          - listitem [ref=e834]:
            - link [ref=e835] [cursor=pointer]:
              - /url: /product_details/43
              - generic [ref=e836]: 
              - text: View Product
  - insertion [ref=e838]
  - contentinfo [ref=e840]:
    - generic [ref=e845]:
      - heading [level=2] [ref=e846]: Subscription
      - generic [ref=e847]:
        - textbox [ref=e848]:
          - /placeholder: Your email address
        - button [ref=e849] [cursor=pointer]:
          - generic [ref=e850]: 
        - paragraph [ref=e851]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e855]: Copyright © 2021 All rights reserved
  - link [ref=e856] [cursor=pointer]:
    - /url: "#top"
    - generic [ref=e857]: 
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
  90 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
  91 |     await products.viewProductButton.click();
> 92 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
  93 |     await products.addquantityInput.fill('2');
  94 |     await products.viewProductAddToCart.click();
  95 | 
  96 | })
```
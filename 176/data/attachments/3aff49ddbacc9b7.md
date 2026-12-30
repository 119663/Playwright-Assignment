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
    - generic [ref=e46]:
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
              - generic [ref=e76]: T-Shirt printing service
              - img [ref=e78]
            - link [ref=e80] [cursor=pointer]:
              - generic [ref=e81]: Frozen Tops For Kids
              - img [ref=e83]
            - link [ref=e85] [cursor=pointer]:
              - generic [ref=e86]: Little Girls Mr. Panda Shirt
              - img [ref=e88]
            - link [ref=e90] [cursor=pointer]:
              - generic [ref=e91]: Cotton Mull Embroidered Dress
              - img [ref=e93]
            - link [ref=e95] [cursor=pointer]:
              - generic [ref=e96]: Dress rental service
              - img [ref=e98]
            - link [ref=e100] [cursor=pointer]:
              - generic [ref=e101]: Automation practice website
              - img [ref=e103]
            - link [ref=e105] [cursor=pointer]:
              - generic [ref=e106]: API testing
              - img [ref=e108]
            - link [ref=e110] [cursor=pointer]:
              - generic [ref=e111]: Denim jeans retailer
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
      - iframe [ref=e144]:
        
    - generic [ref=e146]:
      - heading [level=2] [ref=e147]: All Products
      - generic [ref=e149]:
        - generic [ref=e150]:
          - generic [ref=e151]:
            - img [ref=e152]
            - heading [level=2] [ref=e153]: Rs. 500
            - paragraph [ref=e154]:
              - link [ref=e155] [cursor=pointer]:
                - /url: "#"
                - img [ref=e156]
                - text: Blue Top
            - generic [ref=e158] [cursor=pointer]:
              - generic [ref=e159]: 
              - text: Add to cart
          - generic [ref=e160]:
            - heading [level=2] [ref=e161]: Rs. 500
            - paragraph [ref=e162]: Blue Top
            - generic [ref=e163] [cursor=pointer]:
              - generic [ref=e164]: 
              - text: Add to cart
        - list [ref=e166]:
          - listitem [ref=e167]:
            - link [ref=e168] [cursor=pointer]:
              - /url: /product_details/1
              - generic [ref=e169]: 
              - text: View Product
      - generic [ref=e171]:
        - generic [ref=e172]:
          - generic [ref=e173]:
            - img [ref=e174]
            - heading [level=2] [ref=e175]: Rs. 400
            - paragraph [ref=e176]:
              - link [ref=e177] [cursor=pointer]:
                - /url: "#"
                - img [ref=e178]
                - text: Men Tshirt
            - generic [ref=e180] [cursor=pointer]:
              - generic [ref=e181]: 
              - text: Add to cart
          - generic [ref=e182]:
            - heading [level=2] [ref=e183]: Rs. 400
            - paragraph [ref=e184]: Men Tshirt
            - generic [ref=e185] [cursor=pointer]:
              - generic [ref=e186]: 
              - text: Add to cart
        - list [ref=e188]:
          - listitem [ref=e189]:
            - link [ref=e190] [cursor=pointer]:
              - /url: /product_details/2
              - generic [ref=e191]: 
              - text: View Product
      - generic [ref=e193]:
        - generic [ref=e194]:
          - generic [ref=e195]:
            - img [ref=e196]
            - heading [level=2] [ref=e197]: Rs. 1000
            - paragraph [ref=e198]:
              - link [ref=e199] [cursor=pointer]:
                - /url: "#"
                - img [ref=e200]
                - text: Sleeveless Dress
            - generic [ref=e202] [cursor=pointer]:
              - generic [ref=e203]: 
              - text: Add to cart
          - generic [ref=e204]:
            - heading [level=2] [ref=e205]: Rs. 1000
            - paragraph [ref=e206]: Sleeveless Dress
            - generic [ref=e207] [cursor=pointer]:
              - generic [ref=e208]: 
              - text: Add to cart
        - list [ref=e210]:
          - listitem [ref=e211]:
            - link [ref=e212] [cursor=pointer]:
              - /url: /product_details/3
              - generic [ref=e213]: 
              - text: View Product
      - generic [ref=e215]:
        - generic [ref=e216]:
          - generic [ref=e217]:
            - img [ref=e218]
            - heading [level=2] [ref=e219]: Rs. 1500
            - paragraph [ref=e220]:
              - text: Stylish Dress
              - link [ref=e221] [cursor=pointer]:
                - img [ref=e223]
                - text: Online clothing store
            - generic [ref=e225] [cursor=pointer]:
              - generic [ref=e226]: 
              - text: Add to cart
          - generic [ref=e227]:
            - heading [level=2] [ref=e228]: Rs. 1500
            - paragraph [ref=e229]: Stylish Dress
            - generic [ref=e230] [cursor=pointer]:
              - generic [ref=e231]: 
              - text: Add to cart
        - list [ref=e233]:
          - listitem [ref=e234]:
            - link [ref=e235] [cursor=pointer]:
              - /url: /product_details/4
              - generic [ref=e236]: 
              - text: View Product
      - generic [ref=e238]:
        - generic [ref=e239]:
          - generic [ref=e240]:
            - img [ref=e241]
            - heading [level=2] [ref=e242]: Rs. 600
            - paragraph [ref=e243]: Winter Top
            - generic [ref=e244] [cursor=pointer]:
              - generic [ref=e245]: 
              - text: Add to cart
          - generic [ref=e246]:
            - heading [level=2] [ref=e247]: Rs. 600
            - paragraph [ref=e248]: Winter Top
            - generic [ref=e249] [cursor=pointer]:
              - generic [ref=e250]: 
              - text: Add to cart
        - list [ref=e252]:
          - listitem [ref=e253]:
            - link [ref=e254] [cursor=pointer]:
              - /url: /product_details/5
              - generic [ref=e255]: 
              - text: View Product
      - generic [ref=e257]:
        - generic [ref=e258]:
          - generic [ref=e259]:
            - img [ref=e260]
            - heading [level=2] [ref=e261]: Rs. 400
            - paragraph [ref=e262]: Summer White Top
            - generic [ref=e263] [cursor=pointer]:
              - generic [ref=e264]: 
              - text: Add to cart
          - generic [ref=e265]:
            - heading [level=2] [ref=e266]: Rs. 400
            - paragraph [ref=e267]: Summer White Top
            - generic [ref=e268] [cursor=pointer]:
              - generic [ref=e269]: 
              - text: Add to cart
        - list [ref=e271]:
          - listitem [ref=e272]:
            - link [ref=e273] [cursor=pointer]:
              - /url: /product_details/6
              - generic [ref=e274]: 
              - text: View Product
      - generic [ref=e276]:
        - generic [ref=e277]:
          - generic [ref=e278]:
            - img [ref=e279]
            - heading [level=2] [ref=e280]: Rs. 1000
            - paragraph [ref=e281]: Madame Top For Women
            - generic [ref=e282] [cursor=pointer]:
              - generic [ref=e283]: 
              - text: Add to cart
          - generic [ref=e284]:
            - heading [level=2] [ref=e285]: Rs. 1000
            - paragraph [ref=e286]: Madame Top For Women
            - generic [ref=e287] [cursor=pointer]:
              - generic [ref=e288]: 
              - text: Add to cart
        - list [ref=e290]:
          - listitem [ref=e291]:
            - link [ref=e292] [cursor=pointer]:
              - /url: /product_details/7
              - generic [ref=e293]: 
              - text: View Product
      - generic [ref=e295]:
        - generic [ref=e296]:
          - generic [ref=e297]:
            - img [ref=e298]
            - heading [level=2] [ref=e299]: Rs. 700
            - paragraph [ref=e300]: Fancy Green Top
            - generic [ref=e301] [cursor=pointer]:
              - generic [ref=e302]: 
              - text: Add to cart
          - generic [ref=e303]:
            - heading [level=2] [ref=e304]: Rs. 700
            - paragraph [ref=e305]: Fancy Green Top
            - generic [ref=e306] [cursor=pointer]:
              - generic [ref=e307]: 
              - text: Add to cart
        - list [ref=e309]:
          - listitem [ref=e310]:
            - link [ref=e311] [cursor=pointer]:
              - /url: /product_details/8
              - generic [ref=e312]: 
              - text: View Product
      - generic [ref=e314]:
        - generic [ref=e315]:
          - generic [ref=e316]:
            - img [ref=e317]
            - heading [level=2] [ref=e318]: Rs. 499
            - paragraph [ref=e319]: Sleeves Printed Top - White
            - generic [ref=e320] [cursor=pointer]:
              - generic [ref=e321]: 
              - text: Add to cart
          - generic [ref=e322]:
            - heading [level=2] [ref=e323]: Rs. 499
            - paragraph [ref=e324]: Sleeves Printed Top - White
            - generic [ref=e325] [cursor=pointer]:
              - generic [ref=e326]: 
              - text: Add to cart
        - list [ref=e328]:
          - listitem [ref=e329]:
            - link [ref=e330] [cursor=pointer]:
              - /url: /product_details/11
              - generic [ref=e331]: 
              - text: View Product
      - generic [ref=e333]:
        - generic [ref=e334]:
          - generic [ref=e335]:
            - img [ref=e336]
            - heading [level=2] [ref=e337]: Rs. 359
            - paragraph [ref=e338]:
              - text: Half Sleeves Top Schiffli Detailing - Pink
              - link [ref=e339] [cursor=pointer]:
                - img [ref=e341]
                - text: Sleeveless top variations
            - generic [ref=e343] [cursor=pointer]:
              - generic [ref=e344]: 
              - text: Add to cart
          - generic [ref=e345]:
            - heading [level=2] [ref=e346]: Rs. 359
            - paragraph [ref=e347]: Half Sleeves Top Schiffli Detailing - Pink
            - generic [ref=e348] [cursor=pointer]:
              - generic [ref=e349]: 
              - text: Add to cart
        - list [ref=e351]:
          - listitem [ref=e352]:
            - link [ref=e353] [cursor=pointer]:
              - /url: /product_details/12
              - generic [ref=e354]: 
              - text: View Product
      - generic [ref=e356]:
        - generic [ref=e357]:
          - generic [ref=e358]:
            - img [ref=e359]
            - heading [level=2] [ref=e360]: Rs. 278
            - paragraph [ref=e361]: Frozen Tops For Kids
            - generic [ref=e362] [cursor=pointer]:
              - generic [ref=e363]: 
              - text: Add to cart
          - generic [ref=e364]:
            - heading [level=2] [ref=e365]: Rs. 278
            - paragraph [ref=e366]: Frozen Tops For Kids
            - generic [ref=e367] [cursor=pointer]:
              - generic [ref=e368]: 
              - text: Add to cart
        - list [ref=e370]:
          - listitem [ref=e371]:
            - link [ref=e372] [cursor=pointer]:
              - /url: /product_details/13
              - generic [ref=e373]: 
              - text: View Product
      - generic [ref=e375]:
        - generic [ref=e376]:
          - generic [ref=e377]:
            - img [ref=e378]
            - heading [level=2] [ref=e379]: Rs. 679
            - paragraph [ref=e380]: Full Sleeves Top Cherry - Pink
            - generic [ref=e381] [cursor=pointer]:
              - generic [ref=e382]: 
              - text: Add to cart
          - generic [ref=e383]:
            - heading [level=2] [ref=e384]: Rs. 679
            - paragraph [ref=e385]: Full Sleeves Top Cherry - Pink
            - generic [ref=e386] [cursor=pointer]:
              - generic [ref=e387]: 
              - text: Add to cart
        - list [ref=e389]:
          - listitem [ref=e390]:
            - link [ref=e391] [cursor=pointer]:
              - /url: /product_details/14
              - generic [ref=e392]: 
              - text: View Product
      - generic [ref=e394]:
        - generic [ref=e395]:
          - generic [ref=e396]:
            - img [ref=e397]
            - heading [level=2] [ref=e398]: Rs. 315
            - paragraph [ref=e399]: Printed Off Shoulder Top - White
            - generic [ref=e400] [cursor=pointer]:
              - generic [ref=e401]: 
              - text: Add to cart
          - generic [ref=e402]:
            - heading [level=2] [ref=e403]: Rs. 315
            - paragraph [ref=e404]: Printed Off Shoulder Top - White
            - generic [ref=e405] [cursor=pointer]:
              - generic [ref=e406]: 
              - text: Add to cart
        - list [ref=e408]:
          - listitem [ref=e409]:
            - link [ref=e410] [cursor=pointer]:
              - /url: /product_details/15
              - generic [ref=e411]: 
              - text: View Product
      - generic [ref=e413]:
        - generic [ref=e414]:
          - generic [ref=e415]:
            - img [ref=e416]
            - heading [level=2] [ref=e417]: Rs. 478
            - paragraph [ref=e418]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e419] [cursor=pointer]:
              - generic [ref=e420]: 
              - text: Add to cart
          - generic [ref=e421]:
            - heading [level=2] [ref=e422]: Rs. 478
            - paragraph [ref=e423]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e424] [cursor=pointer]:
              - generic [ref=e425]: 
              - text: Add to cart
        - list [ref=e427]:
          - listitem [ref=e428]:
            - link [ref=e429] [cursor=pointer]:
              - /url: /product_details/16
              - generic [ref=e430]: 
              - text: View Product
      - generic [ref=e432]:
        - generic [ref=e433]:
          - generic [ref=e434]:
            - img [ref=e435]
            - heading [level=2] [ref=e436]: Rs. 1200
            - paragraph [ref=e437]:
              - text: Little Girls Mr. Panda Shirt
              - link [ref=e438] [cursor=pointer]:
                - img [ref=e440]
                - text: Custom shirt design
            - generic [ref=e442] [cursor=pointer]:
              - generic [ref=e443]: 
              - text: Add to cart
          - generic [ref=e444]:
            - heading [level=2] [ref=e445]: Rs. 1200
            - paragraph [ref=e446]: Little Girls Mr. Panda Shirt
            - generic [ref=e447] [cursor=pointer]:
              - generic [ref=e448]: 
              - text: Add to cart
        - list [ref=e450]:
          - listitem [ref=e451]:
            - link [ref=e452] [cursor=pointer]:
              - /url: /product_details/18
              - generic [ref=e453]: 
              - text: View Product
      - generic [ref=e455]:
        - generic [ref=e456]:
          - generic [ref=e457]:
            - img [ref=e458]
            - heading [level=2] [ref=e459]: Rs. 1050
            - paragraph [ref=e460]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e461] [cursor=pointer]:
              - generic [ref=e462]: 
              - text: Add to cart
          - generic [ref=e463]:
            - heading [level=2] [ref=e464]: Rs. 1050
            - paragraph [ref=e465]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e466] [cursor=pointer]:
              - generic [ref=e467]: 
              - text: Add to cart
        - list [ref=e469]:
          - listitem [ref=e470]:
            - link [ref=e471] [cursor=pointer]:
              - /url: /product_details/19
              - generic [ref=e472]: 
              - text: View Product
      - generic [ref=e474]:
        - generic [ref=e475]:
          - generic [ref=e476]:
            - img [ref=e477]
            - heading [level=2] [ref=e478]: Rs. 1190
            - paragraph [ref=e479]: Cotton Mull Embroidered Dress
            - generic [ref=e480] [cursor=pointer]:
              - generic [ref=e481]: 
              - text: Add to cart
          - generic [ref=e482]:
            - heading [level=2] [ref=e483]: Rs. 1190
            - paragraph [ref=e484]: Cotton Mull Embroidered Dress
            - generic [ref=e485] [cursor=pointer]:
              - generic [ref=e486]: 
              - text: Add to cart
        - list [ref=e488]:
          - listitem [ref=e489]:
            - link [ref=e490] [cursor=pointer]:
              - /url: /product_details/20
              - generic [ref=e491]: 
              - text: View Product
      - generic [ref=e493]:
        - generic [ref=e494]:
          - generic [ref=e495]:
            - img [ref=e496]
            - heading [level=2] [ref=e497]: Rs. 1530
            - paragraph [ref=e498]: Blue Cotton Indie Mickey Dress
            - generic [ref=e499] [cursor=pointer]:
              - generic [ref=e500]: 
              - text: Add to cart
          - generic [ref=e501]:
            - heading [level=2] [ref=e502]: Rs. 1530
            - paragraph [ref=e503]: Blue Cotton Indie Mickey Dress
            - generic [ref=e504] [cursor=pointer]:
              - generic [ref=e505]: 
              - text: Add to cart
        - list [ref=e507]:
          - listitem [ref=e508]:
            - link [ref=e509] [cursor=pointer]:
              - /url: /product_details/21
              - generic [ref=e510]: 
              - text: View Product
      - generic [ref=e512]:
        - generic [ref=e513]:
          - generic [ref=e514]:
            - img [ref=e515]
            - heading [level=2] [ref=e516]: Rs. 1600
            - paragraph [ref=e517]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e518] [cursor=pointer]:
              - generic [ref=e519]: 
              - text: Add to cart
          - generic [ref=e520]:
            - heading [level=2] [ref=e521]: Rs. 1600
            - paragraph [ref=e522]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e523] [cursor=pointer]:
              - generic [ref=e524]: 
              - text: Add to cart
        - list [ref=e526]:
          - listitem [ref=e527]:
            - link [ref=e528] [cursor=pointer]:
              - /url: /product_details/22
              - generic [ref=e529]: 
              - text: View Product
      - generic [ref=e531]:
        - generic [ref=e532]:
          - generic [ref=e533]:
            - img [ref=e534]
            - heading [level=2] [ref=e535]: Rs. 1100
            - paragraph [ref=e536]:
              - text: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - link [ref=e537] [cursor=pointer]:
                - img [ref=e539]
                - text: Online clothing store
            - generic [ref=e541] [cursor=pointer]:
              - generic [ref=e542]: 
              - text: Add to cart
          - generic [ref=e543]:
            - heading [level=2] [ref=e544]: Rs. 1100
            - paragraph [ref=e545]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e546] [cursor=pointer]:
              - generic [ref=e547]: 
              - text: Add to cart
        - list [ref=e549]:
          - listitem [ref=e550]:
            - link [ref=e551] [cursor=pointer]:
              - /url: /product_details/23
              - generic [ref=e552]: 
              - text: View Product
      - generic [ref=e554]:
        - generic [ref=e555]:
          - generic [ref=e556]:
            - img [ref=e557]
            - heading [level=2] [ref=e558]: Rs. 849
            - paragraph [ref=e559]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e560] [cursor=pointer]:
              - generic [ref=e561]: 
              - text: Add to cart
          - generic [ref=e562]:
            - heading [level=2] [ref=e563]: Rs. 849
            - paragraph [ref=e564]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e565] [cursor=pointer]:
              - generic [ref=e566]: 
              - text: Add to cart
        - list [ref=e568]:
          - listitem [ref=e569]:
            - link [ref=e570] [cursor=pointer]:
              - /url: /product_details/24
              - generic [ref=e571]: 
              - text: View Product
      - generic [ref=e573]:
        - generic [ref=e574]:
          - generic [ref=e575]:
            - img [ref=e576]
            - heading [level=2] [ref=e577]: Rs. 1299
            - paragraph [ref=e578]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e579] [cursor=pointer]:
              - generic [ref=e580]: 
              - text: Add to cart
          - generic [ref=e581]:
            - heading [level=2] [ref=e582]: Rs. 1299
            - paragraph [ref=e583]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e584] [cursor=pointer]:
              - generic [ref=e585]: 
              - text: Add to cart
        - list [ref=e587]:
          - listitem [ref=e588]:
            - link [ref=e589] [cursor=pointer]:
              - /url: /product_details/28
              - generic [ref=e590]: 
              - text: View Product
      - generic [ref=e592]:
        - generic [ref=e593]:
          - generic [ref=e594]:
            - img [ref=e595]
            - heading [level=2] [ref=e596]: Rs. 1000
            - paragraph [ref=e597]: Green Side Placket Detail T-Shirt
            - generic [ref=e598] [cursor=pointer]:
              - generic [ref=e599]: 
              - text: Add to cart
          - generic [ref=e600]:
            - heading [level=2] [ref=e601]: Rs. 1000
            - paragraph [ref=e602]: Green Side Placket Detail T-Shirt
            - generic [ref=e603] [cursor=pointer]:
              - generic [ref=e604]: 
              - text: Add to cart
        - list [ref=e606]:
          - listitem [ref=e607]:
            - link [ref=e608] [cursor=pointer]:
              - /url: /product_details/29
              - generic [ref=e609]: 
              - text: View Product
      - generic [ref=e611]:
        - generic [ref=e612]:
          - generic [ref=e613]:
            - img [ref=e614]
            - heading [level=2] [ref=e615]: Rs. 1500
            - paragraph [ref=e616]: Premium Polo T-Shirts
            - generic [ref=e617] [cursor=pointer]:
              - generic [ref=e618]: 
              - text: Add to cart
          - generic [ref=e619]:
            - heading [level=2] [ref=e620]: Rs. 1500
            - paragraph [ref=e621]: Premium Polo T-Shirts
            - generic [ref=e622] [cursor=pointer]:
              - generic [ref=e623]: 
              - text: Add to cart
        - list [ref=e625]:
          - listitem [ref=e626]:
            - link [ref=e627] [cursor=pointer]:
              - /url: /product_details/30
              - generic [ref=e628]: 
              - text: View Product
      - generic [ref=e630]:
        - generic [ref=e631]:
          - generic [ref=e632]:
            - img [ref=e633]
            - heading [level=2] [ref=e634]: Rs. 850
            - paragraph [ref=e635]: Pure Cotton Neon Green Tshirt
            - generic [ref=e636] [cursor=pointer]:
              - generic [ref=e637]: 
              - text: Add to cart
          - generic [ref=e638]:
            - heading [level=2] [ref=e639]: Rs. 850
            - paragraph [ref=e640]: Pure Cotton Neon Green Tshirt
            - generic [ref=e641] [cursor=pointer]:
              - generic [ref=e642]: 
              - text: Add to cart
        - list [ref=e644]:
          - listitem [ref=e645]:
            - link [ref=e646] [cursor=pointer]:
              - /url: /product_details/31
              - generic [ref=e647]: 
              - text: View Product
      - generic [ref=e649]:
        - generic [ref=e650]:
          - generic [ref=e651]:
            - img [ref=e652]
            - heading [level=2] [ref=e653]: Rs. 799
            - paragraph [ref=e654]: Soft Stretch Jeans
            - generic [ref=e655] [cursor=pointer]:
              - generic [ref=e656]: 
              - text: Add to cart
          - generic [ref=e657]:
            - heading [level=2] [ref=e658]: Rs. 799
            - paragraph [ref=e659]: Soft Stretch Jeans
            - generic [ref=e660] [cursor=pointer]:
              - generic [ref=e661]: 
              - text: Add to cart
        - list [ref=e663]:
          - listitem [ref=e664]:
            - link [ref=e665] [cursor=pointer]:
              - /url: /product_details/33
              - generic [ref=e666]: 
              - text: View Product
      - generic [ref=e668]:
        - generic [ref=e669]:
          - generic [ref=e670]:
            - img [ref=e671]
            - heading [level=2] [ref=e672]: Rs. 1200
            - paragraph [ref=e673]: Regular Fit Straight Jeans
            - generic [ref=e674] [cursor=pointer]:
              - generic [ref=e675]: 
              - text: Add to cart
          - generic [ref=e676]:
            - heading [level=2] [ref=e677]: Rs. 1200
            - paragraph [ref=e678]: Regular Fit Straight Jeans
            - generic [ref=e679] [cursor=pointer]:
              - generic [ref=e680]: 
              - text: Add to cart
        - list [ref=e682]:
          - listitem [ref=e683]:
            - link [ref=e684] [cursor=pointer]:
              - /url: /product_details/35
              - generic [ref=e685]: 
              - text: View Product
      - generic [ref=e687]:
        - generic [ref=e688]:
          - generic [ref=e689]:
            - img [ref=e690]
            - heading [level=2] [ref=e691]: Rs. 1400
            - paragraph [ref=e692]: Grunt Blue Slim Fit Jeans
            - generic [ref=e693] [cursor=pointer]:
              - generic [ref=e694]: 
              - text: Add to cart
          - generic [ref=e695]:
            - heading [level=2] [ref=e696]: Rs. 1400
            - paragraph [ref=e697]: Grunt Blue Slim Fit Jeans
            - generic [ref=e698] [cursor=pointer]:
              - generic [ref=e699]: 
              - text: Add to cart
        - list [ref=e701]:
          - listitem [ref=e702]:
            - link [ref=e703] [cursor=pointer]:
              - /url: /product_details/37
              - generic [ref=e704]: 
              - text: View Product
      - generic [ref=e706]:
        - generic [ref=e707]:
          - generic [ref=e708]:
            - img [ref=e709]
            - heading [level=2] [ref=e710]: Rs. 2300
            - paragraph [ref=e711]:
              - text: Rose Pink Embroidered Maxi Dress
              - link [ref=e712] [cursor=pointer]:
                - img [ref=e714]
                - text: Online clothing store
            - generic [ref=e716] [cursor=pointer]:
              - generic [ref=e717]: 
              - text: Add to cart
          - generic [ref=e718]:
            - heading [level=2] [ref=e719]: Rs. 2300
            - paragraph [ref=e720]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e721] [cursor=pointer]:
              - generic [ref=e722]: 
              - text: Add to cart
        - list [ref=e724]:
          - listitem [ref=e725]:
            - link [ref=e726] [cursor=pointer]:
              - /url: /product_details/38
              - generic [ref=e727]: 
              - text: View Product
      - generic [ref=e729]:
        - generic [ref=e730]:
          - generic [ref=e731]:
            - img [ref=e732]
            - heading [level=2] [ref=e733]: Rs. 3000
            - paragraph [ref=e734]: Cotton Silk Hand Block Print Saree
            - generic [ref=e735] [cursor=pointer]:
              - generic [ref=e736]: 
              - text: Add to cart
          - generic [ref=e737]:
            - heading [level=2] [ref=e738]: Rs. 3000
            - paragraph [ref=e739]: Cotton Silk Hand Block Print Saree
            - generic [ref=e740] [cursor=pointer]:
              - generic [ref=e741]: 
              - text: Add to cart
        - list [ref=e743]:
          - listitem [ref=e744]:
            - link [ref=e745] [cursor=pointer]:
              - /url: /product_details/39
              - generic [ref=e746]: 
              - text: View Product
      - generic [ref=e748]:
        - generic [ref=e749]:
          - generic [ref=e750]:
            - img [ref=e751]
            - heading [level=2] [ref=e752]: Rs. 3500
            - paragraph [ref=e753]: Rust Red Linen Saree
            - generic [ref=e754] [cursor=pointer]:
              - generic [ref=e755]: 
              - text: Add to cart
          - generic [ref=e756]:
            - heading [level=2] [ref=e757]: Rs. 3500
            - paragraph [ref=e758]: Rust Red Linen Saree
            - generic [ref=e759] [cursor=pointer]:
              - generic [ref=e760]: 
              - text: Add to cart
        - list [ref=e762]:
          - listitem [ref=e763]:
            - link [ref=e764] [cursor=pointer]:
              - /url: /product_details/40
              - generic [ref=e765]: 
              - text: View Product
      - generic [ref=e767]:
        - generic [ref=e768]:
          - generic [ref=e769]:
            - img [ref=e770]
            - heading [level=2] [ref=e771]: Rs. 5000
            - paragraph [ref=e772]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e773] [cursor=pointer]:
              - generic [ref=e774]: 
              - text: Add to cart
          - generic [ref=e775]:
            - heading [level=2] [ref=e776]: Rs. 5000
            - paragraph [ref=e777]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e778] [cursor=pointer]:
              - generic [ref=e779]: 
              - text: Add to cart
        - list [ref=e781]:
          - listitem [ref=e782]:
            - link [ref=e783] [cursor=pointer]:
              - /url: /product_details/41
              - generic [ref=e784]: 
              - text: View Product
      - generic [ref=e786]:
        - generic [ref=e787]:
          - generic [ref=e788]:
            - img [ref=e789]
            - heading [level=2] [ref=e790]: Rs. 1400
            - paragraph [ref=e791]: Lace Top For Women
            - generic [ref=e792] [cursor=pointer]:
              - generic [ref=e793]: 
              - text: Add to cart
          - generic [ref=e794]:
            - heading [level=2] [ref=e795]: Rs. 1400
            - paragraph [ref=e796]: Lace Top For Women
            - generic [ref=e797] [cursor=pointer]:
              - generic [ref=e798]: 
              - text: Add to cart
        - list [ref=e800]:
          - listitem [ref=e801]:
            - link [ref=e802] [cursor=pointer]:
              - /url: /product_details/42
              - generic [ref=e803]: 
              - text: View Product
      - generic [ref=e805]:
        - generic [ref=e806]:
          - generic [ref=e807]:
            - img [ref=e808]
            - heading [level=2] [ref=e809]: Rs. 1389
            - paragraph [ref=e810]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e811] [cursor=pointer]:
              - generic [ref=e812]: 
              - text: Add to cart
          - generic [ref=e813]:
            - heading [level=2] [ref=e814]: Rs. 1389
            - paragraph [ref=e815]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e816] [cursor=pointer]:
              - generic [ref=e817]: 
              - text: Add to cart
        - list [ref=e819]:
          - listitem [ref=e820]:
            - link [ref=e821] [cursor=pointer]:
              - /url: /product_details/43
              - generic [ref=e822]: 
              - text: View Product
  - contentinfo [ref=e823]:
    - insertion [ref=e825]
    - generic [ref=e831]:
      - heading [level=2] [ref=e832]: Subscription
      - generic [ref=e833]:
        - textbox [ref=e834]:
          - /placeholder: Your email address
        - button [ref=e835] [cursor=pointer]:
          - generic [ref=e836]: 
        - paragraph [ref=e837]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e841]: Copyright © 2021 All rights reserved
  - link [ref=e842] [cursor=pointer]:
    - /url: "#top"
    - generic [ref=e843]: 
  - insertion [ref=e845]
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
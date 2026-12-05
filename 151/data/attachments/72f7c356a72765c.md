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
      - insertion [ref=e87]:
        - generic [ref=e90]:
          - heading [level=2] [ref=e92]: Discover more
          - link [ref=e93] [cursor=pointer]:
            - generic [ref=e94]: Automation skills training
            - img [ref=e96]
          - link [ref=e98] [cursor=pointer]:
            - generic [ref=e99]: Beginner automation tutorials
            - img [ref=e101]
          - link [ref=e103] [cursor=pointer]:
            - generic [ref=e104]: Advanced automation courses
            - img [ref=e106]
          - link [ref=e108] [cursor=pointer]:
            - generic [ref=e109]: Test automation tools
            - img [ref=e111]
          - link [ref=e113] [cursor=pointer]:
            - generic [ref=e114]: Automation practice platform
            - img [ref=e116]
          - link [ref=e118] [cursor=pointer]:
            - generic [ref=e119]: Software testing services
            - img [ref=e121]
          - link [ref=e123] [cursor=pointer]:
            - generic [ref=e124]: Source Robotics
            - img [ref=e126]
          - link [ref=e128] [cursor=pointer]:
            - generic [ref=e129]: QA engineer training
            - img [ref=e131]
      - generic [ref=e133]:
        - heading [level=2] [ref=e134]: Brands
        - list [ref=e136]:
          - listitem [ref=e137]:
            - link [ref=e138] [cursor=pointer]:
              - /url: /brand_products/Polo
              - generic [ref=e139]: (6)
              - text: Polo
          - listitem [ref=e140]:
            - link [ref=e141] [cursor=pointer]:
              - /url: /brand_products/H&M
              - generic [ref=e142]: (5)
              - text: H&M
          - listitem [ref=e143]:
            - link [ref=e144] [cursor=pointer]:
              - /url: /brand_products/Madame
              - generic [ref=e145]: (5)
              - text: Madame
          - listitem [ref=e146]:
            - link [ref=e147] [cursor=pointer]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e148]: (3)
              - text: Mast & Harbour
          - listitem [ref=e149]:
            - link [ref=e150] [cursor=pointer]:
              - /url: /brand_products/Babyhug
              - generic [ref=e151]: (4)
              - text: Babyhug
          - listitem [ref=e152]:
            - link [ref=e153] [cursor=pointer]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e154]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e155]:
            - link [ref=e156] [cursor=pointer]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e157]: (3)
              - text: Kookie Kids
          - listitem [ref=e158]:
            - link [ref=e159] [cursor=pointer]:
              - /url: /brand_products/Biba
              - generic [ref=e160]: (5)
              - text: Biba
    - generic [ref=e161]:
      - generic [ref=e162]:
        - heading [level=2] [ref=e163]: Features Items
        - generic [ref=e165]:
          - generic [ref=e166]:
            - generic [ref=e167]:
              - img [ref=e168]
              - heading [level=2] [ref=e169]: Rs. 500
              - paragraph [ref=e170]: Blue Top
              - generic [ref=e171] [cursor=pointer]:
                - generic [ref=e172]: 
                - text: Add to cart
            - generic [ref=e173]:
              - heading [level=2] [ref=e174]: Rs. 500
              - paragraph [ref=e175]: Blue Top
              - generic [ref=e176] [cursor=pointer]:
                - generic [ref=e177]: 
                - text: Add to cart
          - list [ref=e179]:
            - listitem [ref=e180]:
              - link [ref=e181] [cursor=pointer]:
                - /url: /product_details/1
                - generic [ref=e182]: 
                - text: View Product
        - generic [ref=e184]:
          - generic [ref=e185]:
            - generic [ref=e186]:
              - img [ref=e187]
              - heading [level=2] [ref=e188]: Rs. 400
              - paragraph [ref=e189]:
                - text: Men
                - link [ref=e190] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e191]
                  - text: Tshirt
                - link [ref=e193] [cursor=pointer]:
                  - img [ref=e195]
                  - text: Shop T-Shirts
              - generic [ref=e197] [cursor=pointer]:
                - generic [ref=e198]: 
                - text: Add to cart
            - generic [ref=e199]:
              - heading [level=2] [ref=e200]: Rs. 400
              - paragraph [ref=e201]: Men Tshirt
              - generic [ref=e202] [cursor=pointer]:
                - generic [ref=e203]: 
                - text: Add to cart
          - list [ref=e205]:
            - listitem [ref=e206]:
              - link [ref=e207] [cursor=pointer]:
                - /url: /product_details/2
                - generic [ref=e208]: 
                - text: View Product
        - generic [ref=e210]:
          - generic [ref=e211]:
            - generic [ref=e212]:
              - img [ref=e213]
              - heading [level=2] [ref=e214]: Rs. 1000
              - paragraph [ref=e215]: Sleeveless Dress
              - generic [ref=e216] [cursor=pointer]:
                - generic [ref=e217]: 
                - text: Add to cart
            - generic [ref=e218]:
              - heading [level=2] [ref=e219]: Rs. 1000
              - paragraph [ref=e220]: Sleeveless Dress
              - generic [ref=e221] [cursor=pointer]:
                - generic [ref=e222]: 
                - text: Add to cart
          - list [ref=e224]:
            - listitem [ref=e225]:
              - link [ref=e226] [cursor=pointer]:
                - /url: /product_details/3
                - generic [ref=e227]: 
                - text: View Product
        - generic [ref=e229]:
          - generic [ref=e230]:
            - generic [ref=e231]:
              - img [ref=e232]
              - heading [level=2] [ref=e233]: Rs. 1500
              - paragraph [ref=e234]: Stylish Dress
              - generic [ref=e235] [cursor=pointer]:
                - generic [ref=e236]: 
                - text: Add to cart
            - generic [ref=e237]:
              - heading [level=2] [ref=e238]: Rs. 1500
              - paragraph [ref=e239]: Stylish Dress
              - generic [ref=e240] [cursor=pointer]:
                - generic [ref=e241]: 
                - text: Add to cart
          - list [ref=e243]:
            - listitem [ref=e244]:
              - link [ref=e245] [cursor=pointer]:
                - /url: /product_details/4
                - generic [ref=e246]: 
                - text: View Product
        - generic [ref=e248]:
          - generic [ref=e249]:
            - generic [ref=e250]:
              - img [ref=e251]
              - heading [level=2] [ref=e252]: Rs. 600
              - paragraph [ref=e253]: Winter Top
              - generic [ref=e254] [cursor=pointer]:
                - generic [ref=e255]: 
                - text: Add to cart
            - generic [ref=e256]:
              - heading [level=2] [ref=e257]: Rs. 600
              - paragraph [ref=e258]: Winter Top
              - generic [ref=e259] [cursor=pointer]:
                - generic [ref=e260]: 
                - text: Add to cart
          - list [ref=e262]:
            - listitem [ref=e263]:
              - link [ref=e264] [cursor=pointer]:
                - /url: /product_details/5
                - generic [ref=e265]: 
                - text: View Product
        - generic [ref=e267]:
          - generic [ref=e268]:
            - generic [ref=e269]:
              - img [ref=e270]
              - heading [level=2] [ref=e271]: Rs. 400
              - paragraph [ref=e272]: Summer White Top
              - generic [ref=e273] [cursor=pointer]:
                - generic [ref=e274]: 
                - text: Add to cart
            - generic [ref=e275]:
              - heading [level=2] [ref=e276]: Rs. 400
              - paragraph [ref=e277]: Summer White Top
              - generic [ref=e278] [cursor=pointer]:
                - generic [ref=e279]: 
                - text: Add to cart
          - list [ref=e281]:
            - listitem [ref=e282]:
              - link [ref=e283] [cursor=pointer]:
                - /url: /product_details/6
                - generic [ref=e284]: 
                - text: View Product
        - generic [ref=e286]:
          - generic [ref=e287]:
            - generic [ref=e288]:
              - img [ref=e289]
              - heading [level=2] [ref=e290]: Rs. 1000
              - paragraph [ref=e291]: Madame Top For Women
              - generic [ref=e292] [cursor=pointer]:
                - generic [ref=e293]: 
                - text: Add to cart
            - generic [ref=e294]:
              - heading [level=2] [ref=e295]: Rs. 1000
              - paragraph [ref=e296]: Madame Top For Women
              - generic [ref=e297] [cursor=pointer]:
                - generic [ref=e298]: 
                - text: Add to cart
          - list [ref=e300]:
            - listitem [ref=e301]:
              - link [ref=e302] [cursor=pointer]:
                - /url: /product_details/7
                - generic [ref=e303]: 
                - text: View Product
        - generic [ref=e305]:
          - generic [ref=e306]:
            - generic [ref=e307]:
              - img [ref=e308]
              - heading [level=2] [ref=e309]: Rs. 700
              - paragraph [ref=e310]: Fancy Green Top
              - generic [ref=e311] [cursor=pointer]:
                - generic [ref=e312]: 
                - text: Add to cart
            - generic [ref=e313]:
              - heading [level=2] [ref=e314]: Rs. 700
              - paragraph [ref=e315]: Fancy Green Top
              - generic [ref=e316] [cursor=pointer]:
                - generic [ref=e317]: 
                - text: Add to cart
          - list [ref=e319]:
            - listitem [ref=e320]:
              - link [ref=e321] [cursor=pointer]:
                - /url: /product_details/8
                - generic [ref=e322]: 
                - text: View Product
        - generic [ref=e324]:
          - generic [ref=e325]:
            - generic [ref=e326]:
              - img [ref=e327]
              - heading [level=2] [ref=e328]: Rs. 499
              - paragraph [ref=e329]: Sleeves Printed Top - White
              - generic [ref=e330] [cursor=pointer]:
                - generic [ref=e331]: 
                - text: Add to cart
            - generic [ref=e332]:
              - heading [level=2] [ref=e333]: Rs. 499
              - paragraph [ref=e334]: Sleeves Printed Top - White
              - generic [ref=e335] [cursor=pointer]:
                - generic [ref=e336]: 
                - text: Add to cart
          - list [ref=e338]:
            - listitem [ref=e339]:
              - link [ref=e340] [cursor=pointer]:
                - /url: /product_details/11
                - generic [ref=e341]: 
                - text: View Product
        - generic [ref=e343]:
          - generic [ref=e344]:
            - generic [ref=e345]:
              - img [ref=e346]
              - heading [level=2] [ref=e347]: Rs. 359
              - paragraph [ref=e348]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e349] [cursor=pointer]:
                - generic [ref=e350]: 
                - text: Add to cart
            - generic [ref=e351]:
              - heading [level=2] [ref=e352]: Rs. 359
              - paragraph [ref=e353]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e354] [cursor=pointer]:
                - generic [ref=e355]: 
                - text: Add to cart
          - list [ref=e357]:
            - listitem [ref=e358]:
              - link [ref=e359] [cursor=pointer]:
                - /url: /product_details/12
                - generic [ref=e360]: 
                - text: View Product
        - generic [ref=e362]:
          - generic [ref=e363]:
            - generic [ref=e364]:
              - img [ref=e365]
              - heading [level=2] [ref=e366]: Rs. 278
              - paragraph [ref=e367]: Frozen Tops For Kids
              - generic [ref=e368] [cursor=pointer]:
                - generic [ref=e369]: 
                - text: Add to cart
            - generic [ref=e370]:
              - heading [level=2] [ref=e371]: Rs. 278
              - paragraph [ref=e372]: Frozen Tops For Kids
              - generic [ref=e373] [cursor=pointer]:
                - generic [ref=e374]: 
                - text: Add to cart
          - list [ref=e376]:
            - listitem [ref=e377]:
              - link [ref=e378] [cursor=pointer]:
                - /url: /product_details/13
                - generic [ref=e379]: 
                - text: View Product
        - generic [ref=e381]:
          - generic [ref=e382]:
            - generic [ref=e383]:
              - img [ref=e384]
              - heading [level=2] [ref=e385]: Rs. 679
              - paragraph [ref=e386]: Full Sleeves Top Cherry - Pink
              - generic [ref=e387] [cursor=pointer]:
                - generic [ref=e388]: 
                - text: Add to cart
            - generic [ref=e389]:
              - heading [level=2] [ref=e390]: Rs. 679
              - paragraph [ref=e391]: Full Sleeves Top Cherry - Pink
              - generic [ref=e392] [cursor=pointer]:
                - generic [ref=e393]: 
                - text: Add to cart
          - list [ref=e395]:
            - listitem [ref=e396]:
              - link [ref=e397] [cursor=pointer]:
                - /url: /product_details/14
                - generic [ref=e398]: 
                - text: View Product
        - generic [ref=e400]:
          - generic [ref=e401]:
            - generic [ref=e402]:
              - img [ref=e403]
              - heading [level=2] [ref=e404]: Rs. 315
              - paragraph [ref=e405]: Printed Off Shoulder Top - White
              - generic [ref=e406] [cursor=pointer]:
                - generic [ref=e407]: 
                - text: Add to cart
            - generic [ref=e408]:
              - heading [level=2] [ref=e409]: Rs. 315
              - paragraph [ref=e410]: Printed Off Shoulder Top - White
              - generic [ref=e411] [cursor=pointer]:
                - generic [ref=e412]: 
                - text: Add to cart
          - list [ref=e414]:
            - listitem [ref=e415]:
              - link [ref=e416] [cursor=pointer]:
                - /url: /product_details/15
                - generic [ref=e417]: 
                - text: View Product
        - generic [ref=e419]:
          - generic [ref=e420]:
            - generic [ref=e421]:
              - img [ref=e422]
              - heading [level=2] [ref=e423]: Rs. 478
              - paragraph [ref=e424]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e425] [cursor=pointer]:
                - generic [ref=e426]: 
                - text: Add to cart
            - generic [ref=e427]:
              - heading [level=2] [ref=e428]: Rs. 478
              - paragraph [ref=e429]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e430] [cursor=pointer]:
                - generic [ref=e431]: 
                - text: Add to cart
          - list [ref=e433]:
            - listitem [ref=e434]:
              - link [ref=e435] [cursor=pointer]:
                - /url: /product_details/16
                - generic [ref=e436]: 
                - text: View Product
        - generic [ref=e438]:
          - generic [ref=e439]:
            - generic [ref=e440]:
              - img [ref=e441]
              - heading [level=2] [ref=e442]: Rs. 1200
              - paragraph [ref=e443]: Little Girls Mr. Panda Shirt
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
              - paragraph [ref=e519]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e520] [cursor=pointer]:
                - generic [ref=e521]: 
                - text: Add to cart
            - generic [ref=e522]:
              - heading [level=2] [ref=e523]: Rs. 1600
              - paragraph [ref=e524]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e525] [cursor=pointer]:
                - generic [ref=e526]: 
                - text: Add to cart
          - list [ref=e528]:
            - listitem [ref=e529]:
              - link [ref=e530] [cursor=pointer]:
                - /url: /product_details/22
                - generic [ref=e531]: 
                - text: View Product
        - generic [ref=e533]:
          - generic [ref=e534]:
            - generic [ref=e535]:
              - img [ref=e536]
              - heading [level=2] [ref=e537]: Rs. 1100
              - paragraph [ref=e538]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e539] [cursor=pointer]:
                - generic [ref=e540]: 
                - text: Add to cart
            - generic [ref=e541]:
              - heading [level=2] [ref=e542]: Rs. 1100
              - paragraph [ref=e543]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e544] [cursor=pointer]:
                - generic [ref=e545]: 
                - text: Add to cart
          - list [ref=e547]:
            - listitem [ref=e548]:
              - link [ref=e549] [cursor=pointer]:
                - /url: /product_details/23
                - generic [ref=e550]: 
                - text: View Product
        - generic [ref=e552]:
          - generic [ref=e553]:
            - generic [ref=e554]:
              - img [ref=e555]
              - heading [level=2] [ref=e556]: Rs. 849
              - paragraph [ref=e557]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e558] [cursor=pointer]:
                - generic [ref=e559]: 
                - text: Add to cart
            - generic [ref=e560]:
              - heading [level=2] [ref=e561]: Rs. 849
              - paragraph [ref=e562]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e563] [cursor=pointer]:
                - generic [ref=e564]: 
                - text: Add to cart
          - list [ref=e566]:
            - listitem [ref=e567]:
              - link [ref=e568] [cursor=pointer]:
                - /url: /product_details/24
                - generic [ref=e569]: 
                - text: View Product
        - generic [ref=e571]:
          - generic [ref=e572]:
            - generic [ref=e573]:
              - img [ref=e574]
              - heading [level=2] [ref=e575]: Rs. 1299
              - paragraph [ref=e576]:
                - text: Pure Cotton V-Neck
                - link [ref=e577] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e578]
                  - text: T-Shirt
              - generic [ref=e580] [cursor=pointer]:
                - generic [ref=e581]: 
                - text: Add to cart
            - generic [ref=e582]:
              - heading [level=2] [ref=e583]: Rs. 1299
              - paragraph [ref=e584]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e585] [cursor=pointer]:
                - generic [ref=e586]: 
                - text: Add to cart
          - list [ref=e588]:
            - listitem [ref=e589]:
              - link [ref=e590] [cursor=pointer]:
                - /url: /product_details/28
                - generic [ref=e591]: 
                - text: View Product
        - generic [ref=e593]:
          - generic [ref=e594]:
            - generic [ref=e595]:
              - img [ref=e596]
              - heading [level=2] [ref=e597]: Rs. 1000
              - paragraph [ref=e598]: Green Side Placket Detail T-Shirt
              - generic [ref=e599] [cursor=pointer]:
                - generic [ref=e600]: 
                - text: Add to cart
            - generic [ref=e601]:
              - heading [level=2] [ref=e602]: Rs. 1000
              - paragraph [ref=e603]: Green Side Placket Detail T-Shirt
              - generic [ref=e604] [cursor=pointer]:
                - generic [ref=e605]: 
                - text: Add to cart
          - list [ref=e607]:
            - listitem [ref=e608]:
              - link [ref=e609] [cursor=pointer]:
                - /url: /product_details/29
                - generic [ref=e610]: 
                - text: View Product
        - generic [ref=e612]:
          - generic [ref=e613]:
            - generic [ref=e614]:
              - img [ref=e615]
              - heading [level=2] [ref=e616]: Rs. 1500
              - paragraph [ref=e617]:
                - text: Premium Polo
                - link [ref=e618] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e619]
                  - text: T-Shirts
              - generic [ref=e621] [cursor=pointer]:
                - generic [ref=e622]: 
                - text: Add to cart
            - generic [ref=e623]:
              - heading [level=2] [ref=e624]: Rs. 1500
              - paragraph [ref=e625]: Premium Polo T-Shirts
              - generic [ref=e626] [cursor=pointer]:
                - generic [ref=e627]: 
                - text: Add to cart
          - list [ref=e629]:
            - listitem [ref=e630]:
              - link [ref=e631] [cursor=pointer]:
                - /url: /product_details/30
                - generic [ref=e632]: 
                - text: View Product
        - generic [ref=e634]:
          - generic [ref=e635]:
            - generic [ref=e636]:
              - img [ref=e637]
              - heading [level=2] [ref=e638]: Rs. 850
              - paragraph [ref=e639]: Pure Cotton Neon Green Tshirt
              - generic [ref=e640] [cursor=pointer]:
                - generic [ref=e641]: 
                - text: Add to cart
            - generic [ref=e642]:
              - heading [level=2] [ref=e643]: Rs. 850
              - paragraph [ref=e644]: Pure Cotton Neon Green Tshirt
              - generic [ref=e645] [cursor=pointer]:
                - generic [ref=e646]: 
                - text: Add to cart
          - list [ref=e648]:
            - listitem [ref=e649]:
              - link [ref=e650] [cursor=pointer]:
                - /url: /product_details/31
                - generic [ref=e651]: 
                - text: View Product
        - generic [ref=e653]:
          - generic [ref=e654]:
            - generic [ref=e655]:
              - img [ref=e656]
              - heading [level=2] [ref=e657]: Rs. 799
              - paragraph [ref=e658]: Soft Stretch Jeans
              - generic [ref=e659] [cursor=pointer]:
                - generic [ref=e660]: 
                - text: Add to cart
            - generic [ref=e661]:
              - heading [level=2] [ref=e662]: Rs. 799
              - paragraph [ref=e663]: Soft Stretch Jeans
              - generic [ref=e664] [cursor=pointer]:
                - generic [ref=e665]: 
                - text: Add to cart
          - list [ref=e667]:
            - listitem [ref=e668]:
              - link [ref=e669] [cursor=pointer]:
                - /url: /product_details/33
                - generic [ref=e670]: 
                - text: View Product
        - generic [ref=e672]:
          - generic [ref=e673]:
            - generic [ref=e674]:
              - img [ref=e675]
              - heading [level=2] [ref=e676]: Rs. 1200
              - paragraph [ref=e677]: Regular Fit Straight Jeans
              - generic [ref=e678] [cursor=pointer]:
                - generic [ref=e679]: 
                - text: Add to cart
            - generic [ref=e680]:
              - heading [level=2] [ref=e681]: Rs. 1200
              - paragraph [ref=e682]: Regular Fit Straight Jeans
              - generic [ref=e683] [cursor=pointer]:
                - generic [ref=e684]: 
                - text: Add to cart
          - list [ref=e686]:
            - listitem [ref=e687]:
              - link [ref=e688] [cursor=pointer]:
                - /url: /product_details/35
                - generic [ref=e689]: 
                - text: View Product
        - generic [ref=e691]:
          - generic [ref=e692]:
            - generic [ref=e693]:
              - img [ref=e694]
              - heading [level=2] [ref=e695]: Rs. 1400
              - paragraph [ref=e696]: Grunt Blue Slim Fit Jeans
              - generic [ref=e697] [cursor=pointer]:
                - generic [ref=e698]: 
                - text: Add to cart
            - generic [ref=e699]:
              - heading [level=2] [ref=e700]: Rs. 1400
              - paragraph [ref=e701]: Grunt Blue Slim Fit Jeans
              - generic [ref=e702] [cursor=pointer]:
                - generic [ref=e703]: 
                - text: Add to cart
          - list [ref=e705]:
            - listitem [ref=e706]:
              - link [ref=e707] [cursor=pointer]:
                - /url: /product_details/37
                - generic [ref=e708]: 
                - text: View Product
        - generic [ref=e710]:
          - generic [ref=e711]:
            - generic [ref=e712]:
              - img [ref=e713]
              - heading [level=2] [ref=e714]: Rs. 2300
              - paragraph [ref=e715]: Rose Pink Embroidered Maxi Dress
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
      - generic [ref=e823]:
        - heading [level=2] [ref=e824]: recommended items
        - generic [ref=e825]:
          - generic [ref=e826]:
            - generic [ref=e830]:
              - img [ref=e831]
              - heading [level=2] [ref=e832]: Rs. 500
              - paragraph [ref=e833]: Blue Top
              - generic [ref=e834] [cursor=pointer]:
                - generic [ref=e835]: 
                - text: Add to cart
            - generic [ref=e839]:
              - img [ref=e840]
              - heading [level=2] [ref=e841]: Rs. 400
              - paragraph [ref=e842]: Men Tshirt
              - generic [ref=e843] [cursor=pointer]:
                - generic [ref=e844]: 
                - text: Add to cart
            - generic [ref=e848]:
              - img [ref=e849]
              - heading [level=2] [ref=e850]: Rs. 1000
              - paragraph [ref=e851]: Rs. 1000
              - generic [ref=e852] [cursor=pointer]:
                - generic [ref=e853]: 
                - text: Add to cart
            - text:   
          - link [ref=e854] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e855]: 
          - link [ref=e856] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e857]: 
  - insertion [ref=e859]
  - contentinfo [ref=e861]:
    - generic [ref=e866]:
      - heading [level=2] [ref=e867]: Subscription
      - generic [ref=e868]:
        - textbox [ref=e869]:
          - /placeholder: Your email address
        - button [ref=e870] [cursor=pointer]:
          - generic [ref=e871]: 
        - paragraph [ref=e872]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e876]: Copyright © 2021 All rights reserved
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
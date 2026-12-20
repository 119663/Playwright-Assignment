# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Search for a product
- Location: tests/ui/products.spec.ts:12:5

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
  - generic [ref=e62]:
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
              - generic [ref=e94]: Software Testing Tutorials
              - img [ref=e96]
            - link [ref=e98] [cursor=pointer]:
              - generic [ref=e99]: API Testing Tools
              - img [ref=e101]
            - link [ref=e103] [cursor=pointer]:
              - generic [ref=e104]: API Testing Practice
              - img [ref=e106]
            - link [ref=e108] [cursor=pointer]:
              - generic [ref=e109]: Website Development Services
              - img [ref=e111]
            - link [ref=e113] [cursor=pointer]:
              - generic [ref=e114]: QA Engineer Training
              - img [ref=e116]
            - link [ref=e118] [cursor=pointer]:
              - generic [ref=e119]: Test Case Templates
              - img [ref=e121]
            - link [ref=e123] [cursor=pointer]:
              - generic [ref=e124]: Source Robotics
              - img [ref=e126]
            - link [ref=e128] [cursor=pointer]:
              - generic [ref=e129]: Automation Engineer Jobs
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
                    - text: T-Shirt E-commerce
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
                - paragraph [ref=e234]:
                  - text: Stylish Dress
                  - link [ref=e235] [cursor=pointer]:
                    - img [ref=e237]
                    - text: Dress E-commerce
                - generic [ref=e239] [cursor=pointer]:
                  - generic [ref=e240]: 
                  - text: Add to cart
              - generic [ref=e241]:
                - heading [level=2] [ref=e242]: Rs. 1500
                - paragraph [ref=e243]: Stylish Dress
                - generic [ref=e244] [cursor=pointer]:
                  - generic [ref=e245]: 
                  - text: Add to cart
            - list [ref=e247]:
              - listitem [ref=e248]:
                - link [ref=e249] [cursor=pointer]:
                  - /url: /product_details/4
                  - generic [ref=e250]: 
                  - text: View Product
          - generic [ref=e252]:
            - generic [ref=e253]:
              - generic [ref=e254]:
                - img [ref=e255]
                - heading [level=2] [ref=e256]: Rs. 600
                - paragraph [ref=e257]: Winter Top
                - generic [ref=e258] [cursor=pointer]:
                  - generic [ref=e259]: 
                  - text: Add to cart
              - generic [ref=e260]:
                - heading [level=2] [ref=e261]: Rs. 600
                - paragraph [ref=e262]: Winter Top
                - generic [ref=e263] [cursor=pointer]:
                  - generic [ref=e264]: 
                  - text: Add to cart
            - list [ref=e266]:
              - listitem [ref=e267]:
                - link [ref=e268] [cursor=pointer]:
                  - /url: /product_details/5
                  - generic [ref=e269]: 
                  - text: View Product
          - generic [ref=e271]:
            - generic [ref=e272]:
              - generic [ref=e273]:
                - img [ref=e274]
                - heading [level=2] [ref=e275]: Rs. 400
                - paragraph [ref=e276]: Summer White Top
                - generic [ref=e277] [cursor=pointer]:
                  - generic [ref=e278]: 
                  - text: Add to cart
              - generic [ref=e279]:
                - heading [level=2] [ref=e280]: Rs. 400
                - paragraph [ref=e281]: Summer White Top
                - generic [ref=e282] [cursor=pointer]:
                  - generic [ref=e283]: 
                  - text: Add to cart
            - list [ref=e285]:
              - listitem [ref=e286]:
                - link [ref=e287] [cursor=pointer]:
                  - /url: /product_details/6
                  - generic [ref=e288]: 
                  - text: View Product
          - generic [ref=e290]:
            - generic [ref=e291]:
              - generic [ref=e292]:
                - img [ref=e293]
                - heading [level=2] [ref=e294]: Rs. 1000
                - paragraph [ref=e295]: Madame Top For Women
                - generic [ref=e296] [cursor=pointer]:
                  - generic [ref=e297]: 
                  - text: Add to cart
              - generic [ref=e298]:
                - heading [level=2] [ref=e299]: Rs. 1000
                - paragraph [ref=e300]: Madame Top For Women
                - generic [ref=e301] [cursor=pointer]:
                  - generic [ref=e302]: 
                  - text: Add to cart
            - list [ref=e304]:
              - listitem [ref=e305]:
                - link [ref=e306] [cursor=pointer]:
                  - /url: /product_details/7
                  - generic [ref=e307]: 
                  - text: View Product
          - generic [ref=e309]:
            - generic [ref=e310]:
              - generic [ref=e311]:
                - img [ref=e312]
                - heading [level=2] [ref=e313]: Rs. 700
                - paragraph [ref=e314]: Fancy Green Top
                - generic [ref=e315] [cursor=pointer]:
                  - generic [ref=e316]: 
                  - text: Add to cart
              - generic [ref=e317]:
                - heading [level=2] [ref=e318]: Rs. 700
                - paragraph [ref=e319]: Fancy Green Top
                - generic [ref=e320] [cursor=pointer]:
                  - generic [ref=e321]: 
                  - text: Add to cart
            - list [ref=e323]:
              - listitem [ref=e324]:
                - link [ref=e325] [cursor=pointer]:
                  - /url: /product_details/8
                  - generic [ref=e326]: 
                  - text: View Product
          - generic [ref=e328]:
            - generic [ref=e329]:
              - generic [ref=e330]:
                - img [ref=e331]
                - heading [level=2] [ref=e332]: Rs. 499
                - paragraph [ref=e333]: Sleeves Printed Top - White
                - generic [ref=e334] [cursor=pointer]:
                  - generic [ref=e335]: 
                  - text: Add to cart
              - generic [ref=e336]:
                - heading [level=2] [ref=e337]: Rs. 499
                - paragraph [ref=e338]: Sleeves Printed Top - White
                - generic [ref=e339] [cursor=pointer]:
                  - generic [ref=e340]: 
                  - text: Add to cart
            - list [ref=e342]:
              - listitem [ref=e343]:
                - link [ref=e344] [cursor=pointer]:
                  - /url: /product_details/11
                  - generic [ref=e345]: 
                  - text: View Product
          - generic [ref=e347]:
            - generic [ref=e348]:
              - generic [ref=e349]:
                - img [ref=e350]
                - heading [level=2] [ref=e351]: Rs. 359
                - paragraph [ref=e352]:
                  - text: Half Sleeves Top Schiffli Detailing - Pink
                  - link [ref=e353] [cursor=pointer]:
                    - img [ref=e355]
                    - text: Sleeved Tops Sales
                - generic [ref=e357] [cursor=pointer]:
                  - generic [ref=e358]: 
                  - text: Add to cart
              - generic [ref=e359]:
                - heading [level=2] [ref=e360]: Rs. 359
                - paragraph [ref=e361]: Half Sleeves Top Schiffli Detailing - Pink
                - generic [ref=e362] [cursor=pointer]:
                  - generic [ref=e363]: 
                  - text: Add to cart
            - list [ref=e365]:
              - listitem [ref=e366]:
                - link [ref=e367] [cursor=pointer]:
                  - /url: /product_details/12
                  - generic [ref=e368]: 
                  - text: View Product
          - generic [ref=e370]:
            - generic [ref=e371]:
              - generic [ref=e372]:
                - img [ref=e373]
                - heading [level=2] [ref=e374]: Rs. 278
                - paragraph [ref=e375]: Frozen Tops For Kids
                - generic [ref=e376] [cursor=pointer]:
                  - generic [ref=e377]: 
                  - text: Add to cart
              - generic [ref=e378]:
                - heading [level=2] [ref=e379]: Rs. 278
                - paragraph [ref=e380]: Frozen Tops For Kids
                - generic [ref=e381] [cursor=pointer]:
                  - generic [ref=e382]: 
                  - text: Add to cart
            - list [ref=e384]:
              - listitem [ref=e385]:
                - link [ref=e386] [cursor=pointer]:
                  - /url: /product_details/13
                  - generic [ref=e387]: 
                  - text: View Product
          - generic [ref=e389]:
            - generic [ref=e390]:
              - generic [ref=e391]:
                - img [ref=e392]
                - heading [level=2] [ref=e393]: Rs. 679
                - paragraph [ref=e394]: Full Sleeves Top Cherry - Pink
                - generic [ref=e395] [cursor=pointer]:
                  - generic [ref=e396]: 
                  - text: Add to cart
              - generic [ref=e397]:
                - heading [level=2] [ref=e398]: Rs. 679
                - paragraph [ref=e399]: Full Sleeves Top Cherry - Pink
                - generic [ref=e400] [cursor=pointer]:
                  - generic [ref=e401]: 
                  - text: Add to cart
            - list [ref=e403]:
              - listitem [ref=e404]:
                - link [ref=e405] [cursor=pointer]:
                  - /url: /product_details/14
                  - generic [ref=e406]: 
                  - text: View Product
          - generic [ref=e408]:
            - generic [ref=e409]:
              - generic [ref=e410]:
                - img [ref=e411]
                - heading [level=2] [ref=e412]: Rs. 315
                - paragraph [ref=e413]: Printed Off Shoulder Top - White
                - generic [ref=e414] [cursor=pointer]:
                  - generic [ref=e415]: 
                  - text: Add to cart
              - generic [ref=e416]:
                - heading [level=2] [ref=e417]: Rs. 315
                - paragraph [ref=e418]: Printed Off Shoulder Top - White
                - generic [ref=e419] [cursor=pointer]:
                  - generic [ref=e420]: 
                  - text: Add to cart
            - list [ref=e422]:
              - listitem [ref=e423]:
                - link [ref=e424] [cursor=pointer]:
                  - /url: /product_details/15
                  - generic [ref=e425]: 
                  - text: View Product
          - generic [ref=e427]:
            - generic [ref=e428]:
              - generic [ref=e429]:
                - img [ref=e430]
                - heading [level=2] [ref=e431]: Rs. 478
                - paragraph [ref=e432]: Sleeves Top and Short - Blue & Pink
                - generic [ref=e433] [cursor=pointer]:
                  - generic [ref=e434]: 
                  - text: Add to cart
              - generic [ref=e435]:
                - heading [level=2] [ref=e436]: Rs. 478
                - paragraph [ref=e437]: Sleeves Top and Short - Blue & Pink
                - generic [ref=e438] [cursor=pointer]:
                  - generic [ref=e439]: 
                  - text: Add to cart
            - list [ref=e441]:
              - listitem [ref=e442]:
                - link [ref=e443] [cursor=pointer]:
                  - /url: /product_details/16
                  - generic [ref=e444]: 
                  - text: View Product
          - generic [ref=e446]:
            - generic [ref=e447]:
              - generic [ref=e448]:
                - img [ref=e449]
                - heading [level=2] [ref=e450]: Rs. 1200
                - paragraph [ref=e451]: Little Girls Mr. Panda Shirt
                - generic [ref=e452] [cursor=pointer]:
                  - generic [ref=e453]: 
                  - text: Add to cart
              - generic [ref=e454]:
                - heading [level=2] [ref=e455]: Rs. 1200
                - paragraph [ref=e456]: Little Girls Mr. Panda Shirt
                - generic [ref=e457] [cursor=pointer]:
                  - generic [ref=e458]: 
                  - text: Add to cart
            - list [ref=e460]:
              - listitem [ref=e461]:
                - link [ref=e462] [cursor=pointer]:
                  - /url: /product_details/18
                  - generic [ref=e463]: 
                  - text: View Product
          - generic [ref=e465]:
            - generic [ref=e466]:
              - generic [ref=e467]:
                - img [ref=e468]
                - heading [level=2] [ref=e469]: Rs. 1050
                - paragraph [ref=e470]: Sleeveless Unicorn Patch Gown - Pink
                - generic [ref=e471] [cursor=pointer]:
                  - generic [ref=e472]: 
                  - text: Add to cart
              - generic [ref=e473]:
                - heading [level=2] [ref=e474]: Rs. 1050
                - paragraph [ref=e475]: Sleeveless Unicorn Patch Gown - Pink
                - generic [ref=e476] [cursor=pointer]:
                  - generic [ref=e477]: 
                  - text: Add to cart
            - list [ref=e479]:
              - listitem [ref=e480]:
                - link [ref=e481] [cursor=pointer]:
                  - /url: /product_details/19
                  - generic [ref=e482]: 
                  - text: View Product
          - generic [ref=e484]:
            - generic [ref=e485]:
              - generic [ref=e486]:
                - img [ref=e487]
                - heading [level=2] [ref=e488]: Rs. 1190
                - paragraph [ref=e489]: Cotton Mull Embroidered Dress
                - generic [ref=e490] [cursor=pointer]:
                  - generic [ref=e491]: 
                  - text: Add to cart
              - generic [ref=e492]:
                - heading [level=2] [ref=e493]: Rs. 1190
                - paragraph [ref=e494]: Cotton Mull Embroidered Dress
                - generic [ref=e495] [cursor=pointer]:
                  - generic [ref=e496]: 
                  - text: Add to cart
            - list [ref=e498]:
              - listitem [ref=e499]:
                - link [ref=e500] [cursor=pointer]:
                  - /url: /product_details/20
                  - generic [ref=e501]: 
                  - text: View Product
          - generic [ref=e503]:
            - generic [ref=e504]:
              - generic [ref=e505]:
                - img [ref=e506]
                - heading [level=2] [ref=e507]: Rs. 1530
                - paragraph [ref=e508]: Blue Cotton Indie Mickey Dress
                - generic [ref=e509] [cursor=pointer]:
                  - generic [ref=e510]: 
                  - text: Add to cart
              - generic [ref=e511]:
                - heading [level=2] [ref=e512]: Rs. 1530
                - paragraph [ref=e513]: Blue Cotton Indie Mickey Dress
                - generic [ref=e514] [cursor=pointer]:
                  - generic [ref=e515]: 
                  - text: Add to cart
            - list [ref=e517]:
              - listitem [ref=e518]:
                - link [ref=e519] [cursor=pointer]:
                  - /url: /product_details/21
                  - generic [ref=e520]: 
                  - text: View Product
          - generic [ref=e522]:
            - generic [ref=e523]:
              - generic [ref=e524]:
                - img [ref=e525]
                - heading [level=2] [ref=e526]: Rs. 1600
                - paragraph [ref=e527]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
                - generic [ref=e528] [cursor=pointer]:
                  - generic [ref=e529]: 
                  - text: Add to cart
              - generic [ref=e530]:
                - heading [level=2] [ref=e531]: Rs. 1600
                - paragraph [ref=e532]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
                - generic [ref=e533] [cursor=pointer]:
                  - generic [ref=e534]: 
                  - text: Add to cart
            - list [ref=e536]:
              - listitem [ref=e537]:
                - link [ref=e538] [cursor=pointer]:
                  - /url: /product_details/22
                  - generic [ref=e539]: 
                  - text: View Product
          - generic [ref=e541]:
            - generic [ref=e542]:
              - generic [ref=e543]:
                - img [ref=e544]
                - heading [level=2] [ref=e545]: Rs. 1100
                - paragraph [ref=e546]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
                - generic [ref=e547] [cursor=pointer]:
                  - generic [ref=e548]: 
                  - text: Add to cart
              - generic [ref=e549]:
                - heading [level=2] [ref=e550]: Rs. 1100
                - paragraph [ref=e551]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
                - generic [ref=e552] [cursor=pointer]:
                  - generic [ref=e553]: 
                  - text: Add to cart
            - list [ref=e555]:
              - listitem [ref=e556]:
                - link [ref=e557] [cursor=pointer]:
                  - /url: /product_details/23
                  - generic [ref=e558]: 
                  - text: View Product
          - generic [ref=e560]:
            - generic [ref=e561]:
              - generic [ref=e562]:
                - img [ref=e563]
                - heading [level=2] [ref=e564]: Rs. 849
                - paragraph [ref=e565]: Colour Blocked Shirt – Sky Blue
                - generic [ref=e566] [cursor=pointer]:
                  - generic [ref=e567]: 
                  - text: Add to cart
              - generic [ref=e568]:
                - heading [level=2] [ref=e569]: Rs. 849
                - paragraph [ref=e570]: Colour Blocked Shirt – Sky Blue
                - generic [ref=e571] [cursor=pointer]:
                  - generic [ref=e572]: 
                  - text: Add to cart
            - list [ref=e574]:
              - listitem [ref=e575]:
                - link [ref=e576] [cursor=pointer]:
                  - /url: /product_details/24
                  - generic [ref=e577]: 
                  - text: View Product
          - generic [ref=e579]:
            - generic [ref=e580]:
              - generic [ref=e581]:
                - img [ref=e582]
                - heading [level=2] [ref=e583]: Rs. 1299
                - paragraph [ref=e584]:
                  - text: Pure Cotton V-Neck
                  - link [ref=e585] [cursor=pointer]:
                    - /url: "#"
                    - img [ref=e586]
                    - text: T-Shirt
                - generic [ref=e588] [cursor=pointer]:
                  - generic [ref=e589]: 
                  - text: Add to cart
              - generic [ref=e590]:
                - heading [level=2] [ref=e591]: Rs. 1299
                - paragraph [ref=e592]: Pure Cotton V-Neck T-Shirt
                - generic [ref=e593] [cursor=pointer]:
                  - generic [ref=e594]: 
                  - text: Add to cart
            - list [ref=e596]:
              - listitem [ref=e597]:
                - link [ref=e598] [cursor=pointer]:
                  - /url: /product_details/28
                  - generic [ref=e599]: 
                  - text: View Product
          - generic [ref=e601]:
            - generic [ref=e602]:
              - generic [ref=e603]:
                - img [ref=e604]
                - heading [level=2] [ref=e605]: Rs. 1000
                - paragraph [ref=e606]: Green Side Placket Detail T-Shirt
                - generic [ref=e607] [cursor=pointer]:
                  - generic [ref=e608]: 
                  - text: Add to cart
              - generic [ref=e609]:
                - heading [level=2] [ref=e610]: Rs. 1000
                - paragraph [ref=e611]: Green Side Placket Detail T-Shirt
                - generic [ref=e612] [cursor=pointer]:
                  - generic [ref=e613]: 
                  - text: Add to cart
            - list [ref=e615]:
              - listitem [ref=e616]:
                - link [ref=e617] [cursor=pointer]:
                  - /url: /product_details/29
                  - generic [ref=e618]: 
                  - text: View Product
          - generic [ref=e620]:
            - generic [ref=e621]:
              - generic [ref=e622]:
                - img [ref=e623]
                - heading [level=2] [ref=e624]: Rs. 1500
                - paragraph [ref=e625]:
                  - text: Premium Polo
                  - link [ref=e626] [cursor=pointer]:
                    - /url: "#"
                    - img [ref=e627]
                    - text: T-Shirts
                - generic [ref=e629] [cursor=pointer]:
                  - generic [ref=e630]: 
                  - text: Add to cart
              - generic [ref=e631]:
                - heading [level=2] [ref=e632]: Rs. 1500
                - paragraph [ref=e633]: Premium Polo T-Shirts
                - generic [ref=e634] [cursor=pointer]:
                  - generic [ref=e635]: 
                  - text: Add to cart
            - list [ref=e637]:
              - listitem [ref=e638]:
                - link [ref=e639] [cursor=pointer]:
                  - /url: /product_details/30
                  - generic [ref=e640]: 
                  - text: View Product
          - generic [ref=e642]:
            - generic [ref=e643]:
              - generic [ref=e644]:
                - img [ref=e645]
                - heading [level=2] [ref=e646]: Rs. 850
                - paragraph [ref=e647]: Pure Cotton Neon Green Tshirt
                - generic [ref=e648] [cursor=pointer]:
                  - generic [ref=e649]: 
                  - text: Add to cart
              - generic [ref=e650]:
                - heading [level=2] [ref=e651]: Rs. 850
                - paragraph [ref=e652]: Pure Cotton Neon Green Tshirt
                - generic [ref=e653] [cursor=pointer]:
                  - generic [ref=e654]: 
                  - text: Add to cart
            - list [ref=e656]:
              - listitem [ref=e657]:
                - link [ref=e658] [cursor=pointer]:
                  - /url: /product_details/31
                  - generic [ref=e659]: 
                  - text: View Product
          - generic [ref=e661]:
            - generic [ref=e662]:
              - generic [ref=e663]:
                - img [ref=e664]
                - heading [level=2] [ref=e665]: Rs. 799
                - paragraph [ref=e666]: Soft Stretch Jeans
                - generic [ref=e667] [cursor=pointer]:
                  - generic [ref=e668]: 
                  - text: Add to cart
              - generic [ref=e669]:
                - heading [level=2] [ref=e670]: Rs. 799
                - paragraph [ref=e671]: Soft Stretch Jeans
                - generic [ref=e672] [cursor=pointer]:
                  - generic [ref=e673]: 
                  - text: Add to cart
            - list [ref=e675]:
              - listitem [ref=e676]:
                - link [ref=e677] [cursor=pointer]:
                  - /url: /product_details/33
                  - generic [ref=e678]: 
                  - text: View Product
          - generic [ref=e680]:
            - generic [ref=e681]:
              - generic [ref=e682]:
                - img [ref=e683]
                - heading [level=2] [ref=e684]: Rs. 1200
                - paragraph [ref=e685]: Regular Fit Straight Jeans
                - generic [ref=e686] [cursor=pointer]:
                  - generic [ref=e687]: 
                  - text: Add to cart
              - generic [ref=e688]:
                - heading [level=2] [ref=e689]: Rs. 1200
                - paragraph [ref=e690]: Regular Fit Straight Jeans
                - generic [ref=e691] [cursor=pointer]:
                  - generic [ref=e692]: 
                  - text: Add to cart
            - list [ref=e694]:
              - listitem [ref=e695]:
                - link [ref=e696] [cursor=pointer]:
                  - /url: /product_details/35
                  - generic [ref=e697]: 
                  - text: View Product
          - generic [ref=e699]:
            - generic [ref=e700]:
              - generic [ref=e701]:
                - img [ref=e702]
                - heading [level=2] [ref=e703]: Rs. 1400
                - paragraph [ref=e704]: Grunt Blue Slim Fit Jeans
                - generic [ref=e705] [cursor=pointer]:
                  - generic [ref=e706]: 
                  - text: Add to cart
              - generic [ref=e707]:
                - heading [level=2] [ref=e708]: Rs. 1400
                - paragraph [ref=e709]: Grunt Blue Slim Fit Jeans
                - generic [ref=e710] [cursor=pointer]:
                  - generic [ref=e711]: 
                  - text: Add to cart
            - list [ref=e713]:
              - listitem [ref=e714]:
                - link [ref=e715] [cursor=pointer]:
                  - /url: /product_details/37
                  - generic [ref=e716]: 
                  - text: View Product
          - generic [ref=e718]:
            - generic [ref=e719]:
              - generic [ref=e720]:
                - img [ref=e721]
                - heading [level=2] [ref=e722]: Rs. 2300
                - paragraph [ref=e723]: Rose Pink Embroidered Maxi Dress
                - generic [ref=e724] [cursor=pointer]:
                  - generic [ref=e725]: 
                  - text: Add to cart
              - generic [ref=e726]:
                - heading [level=2] [ref=e727]: Rs. 2300
                - paragraph [ref=e728]: Rose Pink Embroidered Maxi Dress
                - generic [ref=e729] [cursor=pointer]:
                  - generic [ref=e730]: 
                  - text: Add to cart
            - list [ref=e732]:
              - listitem [ref=e733]:
                - link [ref=e734] [cursor=pointer]:
                  - /url: /product_details/38
                  - generic [ref=e735]: 
                  - text: View Product
          - generic [ref=e737]:
            - generic [ref=e738]:
              - generic [ref=e739]:
                - img [ref=e740]
                - heading [level=2] [ref=e741]: Rs. 3000
                - paragraph [ref=e742]: Cotton Silk Hand Block Print Saree
                - generic [ref=e743] [cursor=pointer]:
                  - generic [ref=e744]: 
                  - text: Add to cart
              - generic [ref=e745]:
                - heading [level=2] [ref=e746]: Rs. 3000
                - paragraph [ref=e747]: Cotton Silk Hand Block Print Saree
                - generic [ref=e748] [cursor=pointer]:
                  - generic [ref=e749]: 
                  - text: Add to cart
            - list [ref=e751]:
              - listitem [ref=e752]:
                - link [ref=e753] [cursor=pointer]:
                  - /url: /product_details/39
                  - generic [ref=e754]: 
                  - text: View Product
          - generic [ref=e756]:
            - generic [ref=e757]:
              - generic [ref=e758]:
                - img [ref=e759]
                - heading [level=2] [ref=e760]: Rs. 3500
                - paragraph [ref=e761]: Rust Red Linen Saree
                - generic [ref=e762] [cursor=pointer]:
                  - generic [ref=e763]: 
                  - text: Add to cart
              - generic [ref=e764]:
                - heading [level=2] [ref=e765]: Rs. 3500
                - paragraph [ref=e766]: Rust Red Linen Saree
                - generic [ref=e767] [cursor=pointer]:
                  - generic [ref=e768]: 
                  - text: Add to cart
            - list [ref=e770]:
              - listitem [ref=e771]:
                - link [ref=e772] [cursor=pointer]:
                  - /url: /product_details/40
                  - generic [ref=e773]: 
                  - text: View Product
          - generic [ref=e775]:
            - generic [ref=e776]:
              - generic [ref=e777]:
                - img [ref=e778]
                - heading [level=2] [ref=e779]: Rs. 5000
                - paragraph [ref=e780]: Beautiful Peacock Blue Cotton Linen Saree
                - generic [ref=e781] [cursor=pointer]:
                  - generic [ref=e782]: 
                  - text: Add to cart
              - generic [ref=e783]:
                - heading [level=2] [ref=e784]: Rs. 5000
                - paragraph [ref=e785]: Beautiful Peacock Blue Cotton Linen Saree
                - generic [ref=e786] [cursor=pointer]:
                  - generic [ref=e787]: 
                  - text: Add to cart
            - list [ref=e789]:
              - listitem [ref=e790]:
                - link [ref=e791] [cursor=pointer]:
                  - /url: /product_details/41
                  - generic [ref=e792]: 
                  - text: View Product
          - generic [ref=e794]:
            - generic [ref=e795]:
              - generic [ref=e796]:
                - img [ref=e797]
                - heading [level=2] [ref=e798]: Rs. 1400
                - paragraph [ref=e799]: Lace Top For Women
                - generic [ref=e800] [cursor=pointer]:
                  - generic [ref=e801]: 
                  - text: Add to cart
              - generic [ref=e802]:
                - heading [level=2] [ref=e803]: Rs. 1400
                - paragraph [ref=e804]: Lace Top For Women
                - generic [ref=e805] [cursor=pointer]:
                  - generic [ref=e806]: 
                  - text: Add to cart
            - list [ref=e808]:
              - listitem [ref=e809]:
                - link [ref=e810] [cursor=pointer]:
                  - /url: /product_details/42
                  - generic [ref=e811]: 
                  - text: View Product
          - generic [ref=e813]:
            - generic [ref=e814]:
              - generic [ref=e815]:
                - img [ref=e816]
                - heading [level=2] [ref=e817]: Rs. 1389
                - paragraph [ref=e818]: GRAPHIC DESIGN MEN T SHIRT - BLUE
                - generic [ref=e819] [cursor=pointer]:
                  - generic [ref=e820]: 
                  - text: Add to cart
              - generic [ref=e821]:
                - heading [level=2] [ref=e822]: Rs. 1389
                - paragraph [ref=e823]: GRAPHIC DESIGN MEN T SHIRT - BLUE
                - generic [ref=e824] [cursor=pointer]:
                  - generic [ref=e825]: 
                  - text: Add to cart
            - list [ref=e827]:
              - listitem [ref=e828]:
                - link [ref=e829] [cursor=pointer]:
                  - /url: /product_details/43
                  - generic [ref=e830]: 
                  - text: View Product
        - generic [ref=e831]:
          - heading [level=2] [ref=e832]: recommended items
          - generic [ref=e833]:
            - generic [ref=e834]:
              - generic [ref=e838]:
                - img [ref=e839]
                - heading [level=2] [ref=e840]: Rs. 500
                - paragraph [ref=e841]: Blue Top
                - generic [ref=e842] [cursor=pointer]:
                  - generic [ref=e843]: 
                  - text: Add to cart
              - generic [ref=e847]:
                - img [ref=e848]
                - heading [level=2] [ref=e849]: Rs. 400
                - paragraph [ref=e850]: Men Tshirt
                - generic [ref=e851] [cursor=pointer]:
                  - generic [ref=e852]: 
                  - text: Add to cart
              - generic [ref=e856]:
                - img [ref=e857]
                - heading [level=2] [ref=e858]: Rs. 1000
                - paragraph [ref=e859]: Rs. 1000
                - generic [ref=e860] [cursor=pointer]:
                  - generic [ref=e861]: 
                  - text: Add to cart
              - text:   
            - link [ref=e862] [cursor=pointer]:
              - /url: "#recommended-item-carousel"
              - generic [ref=e863]: 
            - link [ref=e864] [cursor=pointer]:
              - /url: "#recommended-item-carousel"
              - generic [ref=e865]: 
    - insertion [ref=e867]
  - contentinfo [ref=e869]:
    - generic [ref=e874]:
      - heading [level=2] [ref=e875]: Subscription
      - generic [ref=e876]:
        - textbox [ref=e877]:
          - /placeholder: Your email address
        - button [ref=e878] [cursor=pointer]:
          - generic [ref=e879]: 
        - paragraph [ref=e880]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e884]: Copyright © 2021 All rights reserved
    - insertion [ref=e886]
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
> 17 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
  92 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  93 |     await products.addquantityInput.fill('2');
  94 |     await products.viewProductAddToCart.click();
  95 | 
  96 | })
```
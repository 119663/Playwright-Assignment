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
      - link [ref=e8]:
        - /url: /
        - img [ref=e9]
      - list [ref=e12]:
        - listitem [ref=e13]:
          - link [ref=e14]:
            - /url: /
            - generic [ref=e15]: 
            - text: Home
        - listitem [ref=e16]:
          - link [active] [ref=e17]:
            - /url: /products
            - generic [ref=e18]: 
            - text: Products
        - listitem [ref=e19]:
          - link [ref=e20]:
            - /url: /view_cart
            - generic [ref=e21]: 
            - text: Cart
        - listitem [ref=e22]:
          - link [ref=e23]:
            - /url: /login
            - generic [ref=e24]: 
            - text: Signup / Login
        - listitem [ref=e25]:
          - link [ref=e26]:
            - /url: /test_cases
            - generic [ref=e27]: 
            - text: Test Cases
        - listitem [ref=e28]:
          - link [ref=e29]:
            - /url: /api_list
            - generic [ref=e30]: 
            - text: API Testing
        - listitem [ref=e31]:
          - link [ref=e32]:
            - /url: https://www.youtube.com/c/AutomationExercise
            - generic [ref=e33]: 
            - text: Video Tutorials
        - listitem [ref=e34]:
          - link [ref=e35]:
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
        - link [ref=e51]:
          - /url: /test_cases
          - button [ref=e52] [cursor=pointer]: Test Cases
        - link [ref=e53]:
          - /url: /api_list
          - button [ref=e54] [cursor=pointer]: APIs list for practice
      - img [ref=e56]
    - link [ref=e57]:
      - /url: "#slider-carousel"
      - generic [ref=e58]: 
    - link [ref=e59]:
      - /url: "#slider-carousel"
      - generic [ref=e60]: 
  - generic [ref=e63]:
    - generic [ref=e65]:
      - heading [level=2] [ref=e66]: Category
      - generic [ref=e67]:
        - heading [level=4] [ref=e70]:
          - link [ref=e71]:
            - /url: "#Women"
            - generic [ref=e73]: 
            - text: Women
        - heading [level=4] [ref=e76]:
          - link [ref=e77]:
            - /url: "#Men"
            - generic [ref=e79]: 
            - text: Men
        - heading [level=4] [ref=e82]:
          - link [ref=e83]:
            - /url: "#Kids"
            - generic [ref=e85]: 
            - text: Kids
      - insertion [ref=e87]:
        - generic [ref=e90]:
          - heading [level=2] [ref=e92]: Discover more
          - link [ref=e93] [cursor=pointer]:
            - generic [ref=e94]: Software Testing courses
            - img [ref=e96]
          - link [ref=e98] [cursor=pointer]:
            - generic [ref=e99]: API Testing tutorials
            - img [ref=e101]
          - link [ref=e103] [cursor=pointer]:
            - generic [ref=e104]: API design tools
            - img [ref=e106]
          - link [ref=e108] [cursor=pointer]:
            - generic [ref=e109]: QA Engineer training
            - img [ref=e111]
          - link [ref=e113] [cursor=pointer]:
            - generic [ref=e114]: Test Case templates
            - img [ref=e116]
          - link [ref=e118] [cursor=pointer]:
            - generic [ref=e119]: Automation Engineer jobs
            - img [ref=e121]
          - link [ref=e123] [cursor=pointer]:
            - generic [ref=e124]: Source Robotics
            - img [ref=e126]
          - link [ref=e128] [cursor=pointer]:
            - generic [ref=e129]: Website development services
            - img [ref=e131]
      - generic [ref=e133]:
        - heading [level=2] [ref=e134]: Brands
        - list [ref=e136]:
          - listitem [ref=e137]:
            - link [ref=e138]:
              - /url: /brand_products/Polo
              - generic [ref=e139]: (6)
              - text: Polo
          - listitem [ref=e140]:
            - link [ref=e141]:
              - /url: /brand_products/H&M
              - generic [ref=e142]: (5)
              - text: H&M
          - listitem [ref=e143]:
            - link [ref=e144]:
              - /url: /brand_products/Madame
              - generic [ref=e145]: (5)
              - text: Madame
          - listitem [ref=e146]:
            - link [ref=e147]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e148]: (3)
              - text: Mast & Harbour
          - listitem [ref=e149]:
            - link [ref=e150]:
              - /url: /brand_products/Babyhug
              - generic [ref=e151]: (4)
              - text: Babyhug
          - listitem [ref=e152]:
            - link [ref=e153]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e154]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e155]:
            - link [ref=e156]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e157]: (3)
              - text: Kookie Kids
          - listitem [ref=e158]:
            - link [ref=e159]:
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
              - link [ref=e181]:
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
              - generic [ref=e193] [cursor=pointer]:
                - generic [ref=e194]: 
                - text: Add to cart
            - generic [ref=e195]:
              - heading [level=2] [ref=e196]: Rs. 400
              - paragraph [ref=e197]: Men Tshirt
              - generic [ref=e198] [cursor=pointer]:
                - generic [ref=e199]: 
                - text: Add to cart
          - list [ref=e201]:
            - listitem [ref=e202]:
              - link [ref=e203]:
                - /url: /product_details/2
                - generic [ref=e204]: 
                - text: View Product
        - generic [ref=e206]:
          - generic [ref=e207]:
            - generic [ref=e208]:
              - img [ref=e209]
              - heading [level=2] [ref=e210]: Rs. 1000
              - paragraph [ref=e211]: Sleeveless Dress
              - generic [ref=e212] [cursor=pointer]:
                - generic [ref=e213]: 
                - text: Add to cart
            - generic [ref=e214]:
              - heading [level=2] [ref=e215]: Rs. 1000
              - paragraph [ref=e216]: Sleeveless Dress
              - generic [ref=e217] [cursor=pointer]:
                - generic [ref=e218]: 
                - text: Add to cart
          - list [ref=e220]:
            - listitem [ref=e221]:
              - link [ref=e222]:
                - /url: /product_details/3
                - generic [ref=e223]: 
                - text: View Product
        - generic [ref=e225]:
          - generic [ref=e226]:
            - generic [ref=e227]:
              - img [ref=e228]
              - heading [level=2] [ref=e229]: Rs. 1500
              - paragraph [ref=e230]: Stylish Dress
              - generic [ref=e231] [cursor=pointer]:
                - generic [ref=e232]: 
                - text: Add to cart
            - generic [ref=e233]:
              - heading [level=2] [ref=e234]: Rs. 1500
              - paragraph [ref=e235]: Stylish Dress
              - generic [ref=e236] [cursor=pointer]:
                - generic [ref=e237]: 
                - text: Add to cart
          - list [ref=e239]:
            - listitem [ref=e240]:
              - link [ref=e241]:
                - /url: /product_details/4
                - generic [ref=e242]: 
                - text: View Product
        - generic [ref=e244]:
          - generic [ref=e245]:
            - generic [ref=e246]:
              - img [ref=e247]
              - heading [level=2] [ref=e248]: Rs. 600
              - paragraph [ref=e249]: Winter Top
              - generic [ref=e250] [cursor=pointer]:
                - generic [ref=e251]: 
                - text: Add to cart
            - generic [ref=e252]:
              - heading [level=2] [ref=e253]: Rs. 600
              - paragraph [ref=e254]: Winter Top
              - generic [ref=e255] [cursor=pointer]:
                - generic [ref=e256]: 
                - text: Add to cart
          - list [ref=e258]:
            - listitem [ref=e259]:
              - link [ref=e260]:
                - /url: /product_details/5
                - generic [ref=e261]: 
                - text: View Product
        - generic [ref=e263]:
          - generic [ref=e264]:
            - generic [ref=e265]:
              - img [ref=e266]
              - heading [level=2] [ref=e267]: Rs. 400
              - paragraph [ref=e268]: Summer White Top
              - generic [ref=e269] [cursor=pointer]:
                - generic [ref=e270]: 
                - text: Add to cart
            - generic [ref=e271]:
              - heading [level=2] [ref=e272]: Rs. 400
              - paragraph [ref=e273]: Summer White Top
              - generic [ref=e274] [cursor=pointer]:
                - generic [ref=e275]: 
                - text: Add to cart
          - list [ref=e277]:
            - listitem [ref=e278]:
              - link [ref=e279]:
                - /url: /product_details/6
                - generic [ref=e280]: 
                - text: View Product
        - generic [ref=e282]:
          - generic [ref=e283]:
            - generic [ref=e284]:
              - img [ref=e285]
              - heading [level=2] [ref=e286]: Rs. 1000
              - paragraph [ref=e287]: Madame Top For Women
              - generic [ref=e288] [cursor=pointer]:
                - generic [ref=e289]: 
                - text: Add to cart
            - generic [ref=e290]:
              - heading [level=2] [ref=e291]: Rs. 1000
              - paragraph [ref=e292]: Madame Top For Women
              - generic [ref=e293] [cursor=pointer]:
                - generic [ref=e294]: 
                - text: Add to cart
          - list [ref=e296]:
            - listitem [ref=e297]:
              - link [ref=e298]:
                - /url: /product_details/7
                - generic [ref=e299]: 
                - text: View Product
        - generic [ref=e301]:
          - generic [ref=e302]:
            - generic [ref=e303]:
              - img [ref=e304]
              - heading [level=2] [ref=e305]: Rs. 700
              - paragraph [ref=e306]: Fancy Green Top
              - generic [ref=e307] [cursor=pointer]:
                - generic [ref=e308]: 
                - text: Add to cart
            - generic [ref=e309]:
              - heading [level=2] [ref=e310]: Rs. 700
              - paragraph [ref=e311]: Fancy Green Top
              - generic [ref=e312] [cursor=pointer]:
                - generic [ref=e313]: 
                - text: Add to cart
          - list [ref=e315]:
            - listitem [ref=e316]:
              - link [ref=e317]:
                - /url: /product_details/8
                - generic [ref=e318]: 
                - text: View Product
        - generic [ref=e320]:
          - generic [ref=e321]:
            - generic [ref=e322]:
              - img [ref=e323]
              - heading [level=2] [ref=e324]: Rs. 499
              - paragraph [ref=e325]: Sleeves Printed Top - White
              - generic [ref=e326] [cursor=pointer]:
                - generic [ref=e327]: 
                - text: Add to cart
            - generic [ref=e328]:
              - heading [level=2] [ref=e329]: Rs. 499
              - paragraph [ref=e330]: Sleeves Printed Top - White
              - generic [ref=e331] [cursor=pointer]:
                - generic [ref=e332]: 
                - text: Add to cart
          - list [ref=e334]:
            - listitem [ref=e335]:
              - link [ref=e336]:
                - /url: /product_details/11
                - generic [ref=e337]: 
                - text: View Product
        - generic [ref=e339]:
          - generic [ref=e340]:
            - generic [ref=e341]:
              - img [ref=e342]
              - heading [level=2] [ref=e343]: Rs. 359
              - paragraph [ref=e344]: Half Sleeves Top Schiffli Detailing - Pink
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
              - link [ref=e355]:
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
              - link [ref=e374]:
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
              - link [ref=e393]:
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
              - link [ref=e412]:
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
              - link [ref=e431]:
                - /url: /product_details/16
                - generic [ref=e432]: 
                - text: View Product
        - generic [ref=e434]:
          - generic [ref=e435]:
            - generic [ref=e436]:
              - img [ref=e437]
              - heading [level=2] [ref=e438]: Rs. 1200
              - paragraph [ref=e439]: Little Girls Mr. Panda Shirt
              - generic [ref=e440] [cursor=pointer]:
                - generic [ref=e441]: 
                - text: Add to cart
            - generic [ref=e442]:
              - heading [level=2] [ref=e443]: Rs. 1200
              - paragraph [ref=e444]: Little Girls Mr. Panda Shirt
              - generic [ref=e445] [cursor=pointer]:
                - generic [ref=e446]: 
                - text: Add to cart
          - list [ref=e448]:
            - listitem [ref=e449]:
              - link [ref=e450]:
                - /url: /product_details/18
                - generic [ref=e451]: 
                - text: View Product
        - generic [ref=e453]:
          - generic [ref=e454]:
            - generic [ref=e455]:
              - img [ref=e456]
              - heading [level=2] [ref=e457]: Rs. 1050
              - paragraph [ref=e458]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e459] [cursor=pointer]:
                - generic [ref=e460]: 
                - text: Add to cart
            - generic [ref=e461]:
              - heading [level=2] [ref=e462]: Rs. 1050
              - paragraph [ref=e463]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e464] [cursor=pointer]:
                - generic [ref=e465]: 
                - text: Add to cart
          - list [ref=e467]:
            - listitem [ref=e468]:
              - link [ref=e469]:
                - /url: /product_details/19
                - generic [ref=e470]: 
                - text: View Product
        - generic [ref=e472]:
          - generic [ref=e473]:
            - generic [ref=e474]:
              - img [ref=e475]
              - heading [level=2] [ref=e476]: Rs. 1190
              - paragraph [ref=e477]: Cotton Mull Embroidered Dress
              - generic [ref=e478] [cursor=pointer]:
                - generic [ref=e479]: 
                - text: Add to cart
            - generic [ref=e480]:
              - heading [level=2] [ref=e481]: Rs. 1190
              - paragraph [ref=e482]: Cotton Mull Embroidered Dress
              - generic [ref=e483] [cursor=pointer]:
                - generic [ref=e484]: 
                - text: Add to cart
          - list [ref=e486]:
            - listitem [ref=e487]:
              - link [ref=e488]:
                - /url: /product_details/20
                - generic [ref=e489]: 
                - text: View Product
        - generic [ref=e491]:
          - generic [ref=e492]:
            - generic [ref=e493]:
              - img [ref=e494]
              - heading [level=2] [ref=e495]: Rs. 1530
              - paragraph [ref=e496]: Blue Cotton Indie Mickey Dress
              - generic [ref=e497] [cursor=pointer]:
                - generic [ref=e498]: 
                - text: Add to cart
            - generic [ref=e499]:
              - heading [level=2] [ref=e500]: Rs. 1530
              - paragraph [ref=e501]: Blue Cotton Indie Mickey Dress
              - generic [ref=e502] [cursor=pointer]:
                - generic [ref=e503]: 
                - text: Add to cart
          - list [ref=e505]:
            - listitem [ref=e506]:
              - link [ref=e507]:
                - /url: /product_details/21
                - generic [ref=e508]: 
                - text: View Product
        - generic [ref=e510]:
          - generic [ref=e511]:
            - generic [ref=e512]:
              - img [ref=e513]
              - heading [level=2] [ref=e514]: Rs. 1600
              - paragraph [ref=e515]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e516] [cursor=pointer]:
                - generic [ref=e517]: 
                - text: Add to cart
            - generic [ref=e518]:
              - heading [level=2] [ref=e519]: Rs. 1600
              - paragraph [ref=e520]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e521] [cursor=pointer]:
                - generic [ref=e522]: 
                - text: Add to cart
          - list [ref=e524]:
            - listitem [ref=e525]:
              - link [ref=e526]:
                - /url: /product_details/22
                - generic [ref=e527]: 
                - text: View Product
        - generic [ref=e529]:
          - generic [ref=e530]:
            - generic [ref=e531]:
              - img [ref=e532]
              - heading [level=2] [ref=e533]: Rs. 1100
              - paragraph [ref=e534]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e535] [cursor=pointer]:
                - generic [ref=e536]: 
                - text: Add to cart
            - generic [ref=e537]:
              - heading [level=2] [ref=e538]: Rs. 1100
              - paragraph [ref=e539]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e540] [cursor=pointer]:
                - generic [ref=e541]: 
                - text: Add to cart
          - list [ref=e543]:
            - listitem [ref=e544]:
              - link [ref=e545]:
                - /url: /product_details/23
                - generic [ref=e546]: 
                - text: View Product
        - generic [ref=e548]:
          - generic [ref=e549]:
            - generic [ref=e550]:
              - img [ref=e551]
              - heading [level=2] [ref=e552]: Rs. 849
              - paragraph [ref=e553]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e554] [cursor=pointer]:
                - generic [ref=e555]: 
                - text: Add to cart
            - generic [ref=e556]:
              - heading [level=2] [ref=e557]: Rs. 849
              - paragraph [ref=e558]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e559] [cursor=pointer]:
                - generic [ref=e560]: 
                - text: Add to cart
          - list [ref=e562]:
            - listitem [ref=e563]:
              - link [ref=e564]:
                - /url: /product_details/24
                - generic [ref=e565]: 
                - text: View Product
        - generic [ref=e567]:
          - generic [ref=e568]:
            - generic [ref=e569]:
              - img [ref=e570]
              - heading [level=2] [ref=e571]: Rs. 1299
              - paragraph [ref=e572]:
                - text: Pure Cotton V-Neck
                - link [ref=e573] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e574]
                  - text: T-Shirt
              - generic [ref=e576] [cursor=pointer]:
                - generic [ref=e577]: 
                - text: Add to cart
            - generic [ref=e578]:
              - heading [level=2] [ref=e579]: Rs. 1299
              - paragraph [ref=e580]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e581] [cursor=pointer]:
                - generic [ref=e582]: 
                - text: Add to cart
          - list [ref=e584]:
            - listitem [ref=e585]:
              - link [ref=e586]:
                - /url: /product_details/28
                - generic [ref=e587]: 
                - text: View Product
        - generic [ref=e589]:
          - generic [ref=e590]:
            - generic [ref=e591]:
              - img [ref=e592]
              - heading [level=2] [ref=e593]: Rs. 1000
              - paragraph [ref=e594]: Green Side Placket Detail T-Shirt
              - generic [ref=e595] [cursor=pointer]:
                - generic [ref=e596]: 
                - text: Add to cart
            - generic [ref=e597]:
              - heading [level=2] [ref=e598]: Rs. 1000
              - paragraph [ref=e599]: Green Side Placket Detail T-Shirt
              - generic [ref=e600] [cursor=pointer]:
                - generic [ref=e601]: 
                - text: Add to cart
          - list [ref=e603]:
            - listitem [ref=e604]:
              - link [ref=e605]:
                - /url: /product_details/29
                - generic [ref=e606]: 
                - text: View Product
        - generic [ref=e608]:
          - generic [ref=e609]:
            - generic [ref=e610]:
              - img [ref=e611]
              - heading [level=2] [ref=e612]: Rs. 1500
              - paragraph [ref=e613]:
                - text: Premium Polo
                - link [ref=e614] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e615]
                  - text: T-Shirts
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
              - link [ref=e627]:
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
              - link [ref=e646]:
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
              - link [ref=e665]:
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
              - link [ref=e684]:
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
              - link [ref=e703]:
                - /url: /product_details/37
                - generic [ref=e704]: 
                - text: View Product
        - generic [ref=e706]:
          - generic [ref=e707]:
            - generic [ref=e708]:
              - img [ref=e709]
              - heading [level=2] [ref=e710]: Rs. 2300
              - paragraph [ref=e711]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e712] [cursor=pointer]:
                - generic [ref=e713]: 
                - text: Add to cart
            - generic [ref=e714]:
              - heading [level=2] [ref=e715]: Rs. 2300
              - paragraph [ref=e716]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e717] [cursor=pointer]:
                - generic [ref=e718]: 
                - text: Add to cart
          - list [ref=e720]:
            - listitem [ref=e721]:
              - link [ref=e722]:
                - /url: /product_details/38
                - generic [ref=e723]: 
                - text: View Product
        - generic [ref=e725]:
          - generic [ref=e726]:
            - generic [ref=e727]:
              - img [ref=e728]
              - heading [level=2] [ref=e729]: Rs. 3000
              - paragraph [ref=e730]: Cotton Silk Hand Block Print Saree
              - generic [ref=e731] [cursor=pointer]:
                - generic [ref=e732]: 
                - text: Add to cart
            - generic [ref=e733]:
              - heading [level=2] [ref=e734]: Rs. 3000
              - paragraph [ref=e735]: Cotton Silk Hand Block Print Saree
              - generic [ref=e736] [cursor=pointer]:
                - generic [ref=e737]: 
                - text: Add to cart
          - list [ref=e739]:
            - listitem [ref=e740]:
              - link [ref=e741]:
                - /url: /product_details/39
                - generic [ref=e742]: 
                - text: View Product
        - generic [ref=e744]:
          - generic [ref=e745]:
            - generic [ref=e746]:
              - img [ref=e747]
              - heading [level=2] [ref=e748]: Rs. 3500
              - paragraph [ref=e749]: Rust Red Linen Saree
              - generic [ref=e750] [cursor=pointer]:
                - generic [ref=e751]: 
                - text: Add to cart
            - generic [ref=e752]:
              - heading [level=2] [ref=e753]: Rs. 3500
              - paragraph [ref=e754]: Rust Red Linen Saree
              - generic [ref=e755] [cursor=pointer]:
                - generic [ref=e756]: 
                - text: Add to cart
          - list [ref=e758]:
            - listitem [ref=e759]:
              - link [ref=e760]:
                - /url: /product_details/40
                - generic [ref=e761]: 
                - text: View Product
        - generic [ref=e763]:
          - generic [ref=e764]:
            - generic [ref=e765]:
              - img [ref=e766]
              - heading [level=2] [ref=e767]: Rs. 5000
              - paragraph [ref=e768]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e769] [cursor=pointer]:
                - generic [ref=e770]: 
                - text: Add to cart
            - generic [ref=e771]:
              - heading [level=2] [ref=e772]: Rs. 5000
              - paragraph [ref=e773]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e774] [cursor=pointer]:
                - generic [ref=e775]: 
                - text: Add to cart
          - list [ref=e777]:
            - listitem [ref=e778]:
              - link [ref=e779]:
                - /url: /product_details/41
                - generic [ref=e780]: 
                - text: View Product
        - generic [ref=e782]:
          - generic [ref=e783]:
            - generic [ref=e784]:
              - img [ref=e785]
              - heading [level=2] [ref=e786]: Rs. 1400
              - paragraph [ref=e787]: Lace Top For Women
              - generic [ref=e788] [cursor=pointer]:
                - generic [ref=e789]: 
                - text: Add to cart
            - generic [ref=e790]:
              - heading [level=2] [ref=e791]: Rs. 1400
              - paragraph [ref=e792]: Lace Top For Women
              - generic [ref=e793] [cursor=pointer]:
                - generic [ref=e794]: 
                - text: Add to cart
          - list [ref=e796]:
            - listitem [ref=e797]:
              - link [ref=e798]:
                - /url: /product_details/42
                - generic [ref=e799]: 
                - text: View Product
        - generic [ref=e801]:
          - generic [ref=e802]:
            - generic [ref=e803]:
              - img [ref=e804]
              - heading [level=2] [ref=e805]: Rs. 1389
              - paragraph [ref=e806]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e807] [cursor=pointer]:
                - generic [ref=e808]: 
                - text: Add to cart
            - generic [ref=e809]:
              - heading [level=2] [ref=e810]: Rs. 1389
              - paragraph [ref=e811]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e812] [cursor=pointer]:
                - generic [ref=e813]: 
                - text: Add to cart
          - list [ref=e815]:
            - listitem [ref=e816]:
              - link [ref=e817]:
                - /url: /product_details/43
                - generic [ref=e818]: 
                - text: View Product
      - generic [ref=e819]:
        - heading [level=2] [ref=e820]: recommended items
        - generic [ref=e821]:
          - generic [ref=e822]:
            - generic [ref=e826]:
              - img [ref=e827]
              - heading [level=2] [ref=e828]: Rs. 500
              - paragraph [ref=e829]: Blue Top
              - generic [ref=e830] [cursor=pointer]:
                - generic [ref=e831]: 
                - text: Add to cart
            - generic [ref=e835]:
              - img [ref=e836]
              - heading [level=2] [ref=e837]: Rs. 400
              - paragraph [ref=e838]: Men Tshirt
              - generic [ref=e839] [cursor=pointer]:
                - generic [ref=e840]: 
                - text: Add to cart
            - generic [ref=e844]:
              - img [ref=e845]
              - heading [level=2] [ref=e846]: Rs. 1000
              - paragraph [ref=e847]: Rs. 1000
              - generic [ref=e848] [cursor=pointer]:
                - generic [ref=e849]: 
                - text: Add to cart
            - text:   
          - link [ref=e850]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e851]: 
          - link [ref=e852]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e853]: 
  - insertion [ref=e855]
  - contentinfo [ref=e857]:
    - generic [ref=e862]:
      - heading [level=2] [ref=e863]: Subscription
      - generic [ref=e864]:
        - textbox [ref=e865]:
          - /placeholder: Your email address
        - button [ref=e866] [cursor=pointer]:
          - generic [ref=e867]: 
        - paragraph [ref=e868]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e872]: Copyright © 2021 All rights reserved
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
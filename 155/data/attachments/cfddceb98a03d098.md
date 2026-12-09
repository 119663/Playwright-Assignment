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
            - generic [ref=e94]: Software Testing tutorials
            - img [ref=e96]
          - link [ref=e98] [cursor=pointer]:
            - generic [ref=e99]: API testing tools
            - img [ref=e101]
          - link [ref=e103] [cursor=pointer]:
            - generic [ref=e104]: Test Case templates
            - img [ref=e106]
          - link [ref=e108] [cursor=pointer]:
            - generic [ref=e109]: Automation Engineer training
            - img [ref=e111]
          - link [ref=e113] [cursor=pointer]:
            - generic [ref=e114]: QA engineer resources
            - img [ref=e116]
          - link [ref=e118] [cursor=pointer]:
            - generic [ref=e119]: API documentation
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
              - paragraph [ref=e439]:
                - text: Little Girls Mr. Panda Shirt
                - link [ref=e440] [cursor=pointer]:
                  - img [ref=e442]
                  - text: Browse Clothing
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
              - link [ref=e454]:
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
              - link [ref=e473]:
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
              - link [ref=e492]:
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
              - link [ref=e511]:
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
              - link [ref=e530]:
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
              - link [ref=e549]:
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
              - link [ref=e568]:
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
              - link [ref=e590]:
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
              - link [ref=e609]:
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
              - link [ref=e631]:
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
              - link [ref=e650]:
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
              - link [ref=e669]:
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
              - link [ref=e688]:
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
              - link [ref=e707]:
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
              - link [ref=e726]:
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
              - link [ref=e745]:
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
              - link [ref=e764]:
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
              - link [ref=e783]:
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
              - link [ref=e802]:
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
              - link [ref=e821]:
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
          - link [ref=e854]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e855]: 
          - link [ref=e856]:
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
> 39 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
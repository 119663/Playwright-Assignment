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
              - paragraph [ref=e443]:
                - text: Little Girls Mr. Panda Shirt
                - link [ref=e444] [cursor=pointer]:
                  - img [ref=e446]
                  - text: Browse Clothing
              - generic [ref=e448] [cursor=pointer]:
                - generic [ref=e449]: 
                - text: Add to cart
            - generic [ref=e450]:
              - heading [level=2] [ref=e451]: Rs. 1200
              - paragraph [ref=e452]: Little Girls Mr. Panda Shirt
              - generic [ref=e453] [cursor=pointer]:
                - generic [ref=e454]: 
                - text: Add to cart
          - list [ref=e456]:
            - listitem [ref=e457]:
              - link [ref=e458] [cursor=pointer]:
                - /url: /product_details/18
                - generic [ref=e459]: 
                - text: View Product
        - generic [ref=e461]:
          - generic [ref=e462]:
            - generic [ref=e463]:
              - img [ref=e464]
              - heading [level=2] [ref=e465]: Rs. 1050
              - paragraph [ref=e466]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e467] [cursor=pointer]:
                - generic [ref=e468]: 
                - text: Add to cart
            - generic [ref=e469]:
              - heading [level=2] [ref=e470]: Rs. 1050
              - paragraph [ref=e471]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e472] [cursor=pointer]:
                - generic [ref=e473]: 
                - text: Add to cart
          - list [ref=e475]:
            - listitem [ref=e476]:
              - link [ref=e477] [cursor=pointer]:
                - /url: /product_details/19
                - generic [ref=e478]: 
                - text: View Product
        - generic [ref=e480]:
          - generic [ref=e481]:
            - generic [ref=e482]:
              - img [ref=e483]
              - heading [level=2] [ref=e484]: Rs. 1190
              - paragraph [ref=e485]: Cotton Mull Embroidered Dress
              - generic [ref=e486] [cursor=pointer]:
                - generic [ref=e487]: 
                - text: Add to cart
            - generic [ref=e488]:
              - heading [level=2] [ref=e489]: Rs. 1190
              - paragraph [ref=e490]: Cotton Mull Embroidered Dress
              - generic [ref=e491] [cursor=pointer]:
                - generic [ref=e492]: 
                - text: Add to cart
          - list [ref=e494]:
            - listitem [ref=e495]:
              - link [ref=e496] [cursor=pointer]:
                - /url: /product_details/20
                - generic [ref=e497]: 
                - text: View Product
        - generic [ref=e499]:
          - generic [ref=e500]:
            - generic [ref=e501]:
              - img [ref=e502]
              - heading [level=2] [ref=e503]: Rs. 1530
              - paragraph [ref=e504]: Blue Cotton Indie Mickey Dress
              - generic [ref=e505] [cursor=pointer]:
                - generic [ref=e506]: 
                - text: Add to cart
            - generic [ref=e507]:
              - heading [level=2] [ref=e508]: Rs. 1530
              - paragraph [ref=e509]: Blue Cotton Indie Mickey Dress
              - generic [ref=e510] [cursor=pointer]:
                - generic [ref=e511]: 
                - text: Add to cart
          - list [ref=e513]:
            - listitem [ref=e514]:
              - link [ref=e515] [cursor=pointer]:
                - /url: /product_details/21
                - generic [ref=e516]: 
                - text: View Product
        - generic [ref=e518]:
          - generic [ref=e519]:
            - generic [ref=e520]:
              - img [ref=e521]
              - heading [level=2] [ref=e522]: Rs. 1600
              - paragraph [ref=e523]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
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
                - text: Pure Cotton V-Neck
                - link [ref=e581] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e582]
                  - text: T-Shirt
              - generic [ref=e584] [cursor=pointer]:
                - generic [ref=e585]: 
                - text: Add to cart
            - generic [ref=e586]:
              - heading [level=2] [ref=e587]: Rs. 1299
              - paragraph [ref=e588]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e589] [cursor=pointer]:
                - generic [ref=e590]: 
                - text: Add to cart
          - list [ref=e592]:
            - listitem [ref=e593]:
              - link [ref=e594] [cursor=pointer]:
                - /url: /product_details/28
                - generic [ref=e595]: 
                - text: View Product
        - generic [ref=e597]:
          - generic [ref=e598]:
            - generic [ref=e599]:
              - img [ref=e600]
              - heading [level=2] [ref=e601]: Rs. 1000
              - paragraph [ref=e602]: Green Side Placket Detail T-Shirt
              - generic [ref=e603] [cursor=pointer]:
                - generic [ref=e604]: 
                - text: Add to cart
            - generic [ref=e605]:
              - heading [level=2] [ref=e606]: Rs. 1000
              - paragraph [ref=e607]: Green Side Placket Detail T-Shirt
              - generic [ref=e608] [cursor=pointer]:
                - generic [ref=e609]: 
                - text: Add to cart
          - list [ref=e611]:
            - listitem [ref=e612]:
              - link [ref=e613] [cursor=pointer]:
                - /url: /product_details/29
                - generic [ref=e614]: 
                - text: View Product
        - generic [ref=e616]:
          - generic [ref=e617]:
            - generic [ref=e618]:
              - img [ref=e619]
              - heading [level=2] [ref=e620]: Rs. 1500
              - paragraph [ref=e621]:
                - text: Premium Polo
                - link [ref=e622] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e623]
                  - text: T-Shirts
              - generic [ref=e625] [cursor=pointer]:
                - generic [ref=e626]: 
                - text: Add to cart
            - generic [ref=e627]:
              - heading [level=2] [ref=e628]: Rs. 1500
              - paragraph [ref=e629]: Premium Polo T-Shirts
              - generic [ref=e630] [cursor=pointer]:
                - generic [ref=e631]: 
                - text: Add to cart
          - list [ref=e633]:
            - listitem [ref=e634]:
              - link [ref=e635] [cursor=pointer]:
                - /url: /product_details/30
                - generic [ref=e636]: 
                - text: View Product
        - generic [ref=e638]:
          - generic [ref=e639]:
            - generic [ref=e640]:
              - img [ref=e641]
              - heading [level=2] [ref=e642]: Rs. 850
              - paragraph [ref=e643]: Pure Cotton Neon Green Tshirt
              - generic [ref=e644] [cursor=pointer]:
                - generic [ref=e645]: 
                - text: Add to cart
            - generic [ref=e646]:
              - heading [level=2] [ref=e647]: Rs. 850
              - paragraph [ref=e648]: Pure Cotton Neon Green Tshirt
              - generic [ref=e649] [cursor=pointer]:
                - generic [ref=e650]: 
                - text: Add to cart
          - list [ref=e652]:
            - listitem [ref=e653]:
              - link [ref=e654] [cursor=pointer]:
                - /url: /product_details/31
                - generic [ref=e655]: 
                - text: View Product
        - generic [ref=e657]:
          - generic [ref=e658]:
            - generic [ref=e659]:
              - img [ref=e660]
              - heading [level=2] [ref=e661]: Rs. 799
              - paragraph [ref=e662]: Soft Stretch Jeans
              - generic [ref=e663] [cursor=pointer]:
                - generic [ref=e664]: 
                - text: Add to cart
            - generic [ref=e665]:
              - heading [level=2] [ref=e666]: Rs. 799
              - paragraph [ref=e667]: Soft Stretch Jeans
              - generic [ref=e668] [cursor=pointer]:
                - generic [ref=e669]: 
                - text: Add to cart
          - list [ref=e671]:
            - listitem [ref=e672]:
              - link [ref=e673] [cursor=pointer]:
                - /url: /product_details/33
                - generic [ref=e674]: 
                - text: View Product
        - generic [ref=e676]:
          - generic [ref=e677]:
            - generic [ref=e678]:
              - img [ref=e679]
              - heading [level=2] [ref=e680]: Rs. 1200
              - paragraph [ref=e681]: Regular Fit Straight Jeans
              - generic [ref=e682] [cursor=pointer]:
                - generic [ref=e683]: 
                - text: Add to cart
            - generic [ref=e684]:
              - heading [level=2] [ref=e685]: Rs. 1200
              - paragraph [ref=e686]: Regular Fit Straight Jeans
              - generic [ref=e687] [cursor=pointer]:
                - generic [ref=e688]: 
                - text: Add to cart
          - list [ref=e690]:
            - listitem [ref=e691]:
              - link [ref=e692] [cursor=pointer]:
                - /url: /product_details/35
                - generic [ref=e693]: 
                - text: View Product
        - generic [ref=e695]:
          - generic [ref=e696]:
            - generic [ref=e697]:
              - img [ref=e698]
              - heading [level=2] [ref=e699]: Rs. 1400
              - paragraph [ref=e700]: Grunt Blue Slim Fit Jeans
              - generic [ref=e701] [cursor=pointer]:
                - generic [ref=e702]: 
                - text: Add to cart
            - generic [ref=e703]:
              - heading [level=2] [ref=e704]: Rs. 1400
              - paragraph [ref=e705]: Grunt Blue Slim Fit Jeans
              - generic [ref=e706] [cursor=pointer]:
                - generic [ref=e707]: 
                - text: Add to cart
          - list [ref=e709]:
            - listitem [ref=e710]:
              - link [ref=e711] [cursor=pointer]:
                - /url: /product_details/37
                - generic [ref=e712]: 
                - text: View Product
        - generic [ref=e714]:
          - generic [ref=e715]:
            - generic [ref=e716]:
              - img [ref=e717]
              - heading [level=2] [ref=e718]: Rs. 2300
              - paragraph [ref=e719]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e720] [cursor=pointer]:
                - generic [ref=e721]: 
                - text: Add to cart
            - generic [ref=e722]:
              - heading [level=2] [ref=e723]: Rs. 2300
              - paragraph [ref=e724]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e725] [cursor=pointer]:
                - generic [ref=e726]: 
                - text: Add to cart
          - list [ref=e728]:
            - listitem [ref=e729]:
              - link [ref=e730] [cursor=pointer]:
                - /url: /product_details/38
                - generic [ref=e731]: 
                - text: View Product
        - generic [ref=e733]:
          - generic [ref=e734]:
            - generic [ref=e735]:
              - img [ref=e736]
              - heading [level=2] [ref=e737]: Rs. 3000
              - paragraph [ref=e738]: Cotton Silk Hand Block Print Saree
              - generic [ref=e739] [cursor=pointer]:
                - generic [ref=e740]: 
                - text: Add to cart
            - generic [ref=e741]:
              - heading [level=2] [ref=e742]: Rs. 3000
              - paragraph [ref=e743]: Cotton Silk Hand Block Print Saree
              - generic [ref=e744] [cursor=pointer]:
                - generic [ref=e745]: 
                - text: Add to cart
          - list [ref=e747]:
            - listitem [ref=e748]:
              - link [ref=e749] [cursor=pointer]:
                - /url: /product_details/39
                - generic [ref=e750]: 
                - text: View Product
        - generic [ref=e752]:
          - generic [ref=e753]:
            - generic [ref=e754]:
              - img [ref=e755]
              - heading [level=2] [ref=e756]: Rs. 3500
              - paragraph [ref=e757]: Rust Red Linen Saree
              - generic [ref=e758] [cursor=pointer]:
                - generic [ref=e759]: 
                - text: Add to cart
            - generic [ref=e760]:
              - heading [level=2] [ref=e761]: Rs. 3500
              - paragraph [ref=e762]: Rust Red Linen Saree
              - generic [ref=e763] [cursor=pointer]:
                - generic [ref=e764]: 
                - text: Add to cart
          - list [ref=e766]:
            - listitem [ref=e767]:
              - link [ref=e768] [cursor=pointer]:
                - /url: /product_details/40
                - generic [ref=e769]: 
                - text: View Product
        - generic [ref=e771]:
          - generic [ref=e772]:
            - generic [ref=e773]:
              - img [ref=e774]
              - heading [level=2] [ref=e775]: Rs. 5000
              - paragraph [ref=e776]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e777] [cursor=pointer]:
                - generic [ref=e778]: 
                - text: Add to cart
            - generic [ref=e779]:
              - heading [level=2] [ref=e780]: Rs. 5000
              - paragraph [ref=e781]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e782] [cursor=pointer]:
                - generic [ref=e783]: 
                - text: Add to cart
          - list [ref=e785]:
            - listitem [ref=e786]:
              - link [ref=e787] [cursor=pointer]:
                - /url: /product_details/41
                - generic [ref=e788]: 
                - text: View Product
        - generic [ref=e790]:
          - generic [ref=e791]:
            - generic [ref=e792]:
              - img [ref=e793]
              - heading [level=2] [ref=e794]: Rs. 1400
              - paragraph [ref=e795]: Lace Top For Women
              - generic [ref=e796] [cursor=pointer]:
                - generic [ref=e797]: 
                - text: Add to cart
            - generic [ref=e798]:
              - heading [level=2] [ref=e799]: Rs. 1400
              - paragraph [ref=e800]: Lace Top For Women
              - generic [ref=e801] [cursor=pointer]:
                - generic [ref=e802]: 
                - text: Add to cart
          - list [ref=e804]:
            - listitem [ref=e805]:
              - link [ref=e806] [cursor=pointer]:
                - /url: /product_details/42
                - generic [ref=e807]: 
                - text: View Product
        - generic [ref=e809]:
          - generic [ref=e810]:
            - generic [ref=e811]:
              - img [ref=e812]
              - heading [level=2] [ref=e813]: Rs. 1389
              - paragraph [ref=e814]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e815] [cursor=pointer]:
                - generic [ref=e816]: 
                - text: Add to cart
            - generic [ref=e817]:
              - heading [level=2] [ref=e818]: Rs. 1389
              - paragraph [ref=e819]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e820] [cursor=pointer]:
                - generic [ref=e821]: 
                - text: Add to cart
          - list [ref=e823]:
            - listitem [ref=e824]:
              - link [ref=e825] [cursor=pointer]:
                - /url: /product_details/43
                - generic [ref=e826]: 
                - text: View Product
      - generic [ref=e827]:
        - heading [level=2] [ref=e828]: recommended items
        - generic [ref=e829]:
          - generic [ref=e830]:
            - generic [ref=e834]:
              - img [ref=e835]
              - heading [level=2] [ref=e836]: Rs. 500
              - paragraph [ref=e837]: Blue Top
              - generic [ref=e838] [cursor=pointer]:
                - generic [ref=e839]: 
                - text: Add to cart
            - generic [ref=e843]:
              - img [ref=e844]
              - heading [level=2] [ref=e845]: Rs. 400
              - paragraph [ref=e846]: Men Tshirt
              - generic [ref=e847] [cursor=pointer]:
                - generic [ref=e848]: 
                - text: Add to cart
            - generic [ref=e852]:
              - img [ref=e853]
              - heading [level=2] [ref=e854]: Rs. 1000
              - paragraph [ref=e855]: Rs. 1000
              - generic [ref=e856] [cursor=pointer]:
                - generic [ref=e857]: 
                - text: Add to cart
            - text:   
          - link [ref=e858] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e859]: 
          - link [ref=e860] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e861]: 
  - insertion [ref=e863]
  - contentinfo [ref=e865]:
    - generic [ref=e870]:
      - heading [level=2] [ref=e871]: Subscription
      - generic [ref=e872]:
        - textbox [ref=e873]:
          - /placeholder: Your email address
        - button [ref=e874] [cursor=pointer]:
          - generic [ref=e875]: 
        - paragraph [ref=e876]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e880]: Copyright © 2021 All rights reserved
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
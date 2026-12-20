# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Add a product to cart and checkout
- Location: tests/ui/products.spec.ts:56:5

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
            - generic [ref=e94]: API testing
            - img [ref=e96]
          - link [ref=e98] [cursor=pointer]:
            - generic [ref=e99]: Software Testing Tutorials
            - img [ref=e101]
          - link [ref=e103] [cursor=pointer]:
            - generic [ref=e104]: API Testing Tools
            - img [ref=e106]
          - link [ref=e108] [cursor=pointer]:
            - generic [ref=e109]: API Testing Practice
            - img [ref=e111]
          - link [ref=e113] [cursor=pointer]:
            - generic [ref=e114]: Website Development Services
            - img [ref=e116]
          - link [ref=e118] [cursor=pointer]:
            - generic [ref=e119]: Stylish Dress
            - img [ref=e121]
          - link [ref=e123] [cursor=pointer]:
            - generic [ref=e124]: QA Engineer Training
            - img [ref=e126]
          - link [ref=e128] [cursor=pointer]:
            - generic [ref=e129]: Winter Top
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
              - paragraph [ref=e170]:
                - link [ref=e171] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e172]
                  - text: Blue Top
              - generic [ref=e174] [cursor=pointer]:
                - generic [ref=e175]: 
                - text: Add to cart
            - generic [ref=e176]:
              - heading [level=2] [ref=e177]: Rs. 500
              - paragraph [ref=e178]: Blue Top
              - generic [ref=e179] [cursor=pointer]:
                - generic [ref=e180]: 
                - text: Add to cart
          - list [ref=e182]:
            - listitem [ref=e183]:
              - link [ref=e184] [cursor=pointer]:
                - /url: /product_details/1
                - generic [ref=e185]: 
                - text: View Product
        - generic [ref=e187]:
          - generic [ref=e188]:
            - generic [ref=e189]:
              - img [ref=e190]
              - heading [level=2] [ref=e191]: Rs. 400
              - paragraph [ref=e192]:
                - link [ref=e193] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e194]
                  - text: Men Tshirt
                - link [ref=e196] [cursor=pointer]:
                  - img [ref=e198]
                  - text: T-Shirt E-commerce
              - generic [ref=e200] [cursor=pointer]:
                - generic [ref=e201]: 
                - text: Add to cart
            - generic [ref=e202]:
              - heading [level=2] [ref=e203]: Rs. 400
              - paragraph [ref=e204]: Men Tshirt
              - generic [ref=e205] [cursor=pointer]:
                - generic [ref=e206]: 
                - text: Add to cart
          - list [ref=e208]:
            - listitem [ref=e209]:
              - link [ref=e210] [cursor=pointer]:
                - /url: /product_details/2
                - generic [ref=e211]: 
                - text: View Product
        - generic [ref=e213]:
          - generic [ref=e214]:
            - generic [ref=e215]:
              - img [ref=e216]
              - heading [level=2] [ref=e217]: Rs. 1000
              - paragraph [ref=e218]:
                - link [ref=e219] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e220]
                  - text: Sleeveless Dress
              - generic [ref=e222] [cursor=pointer]:
                - generic [ref=e223]: 
                - text: Add to cart
            - generic [ref=e224]:
              - heading [level=2] [ref=e225]: Rs. 1000
              - paragraph [ref=e226]: Sleeveless Dress
              - generic [ref=e227] [cursor=pointer]:
                - generic [ref=e228]: 
                - text: Add to cart
          - list [ref=e230]:
            - listitem [ref=e231]:
              - link [ref=e232] [cursor=pointer]:
                - /url: /product_details/3
                - generic [ref=e233]: 
                - text: View Product
        - generic [ref=e235]:
          - generic [ref=e236]:
            - generic [ref=e237]:
              - img [ref=e238]
              - heading [level=2] [ref=e239]: Rs. 1500
              - paragraph [ref=e240]:
                - text: Stylish Dress
                - link [ref=e241] [cursor=pointer]:
                  - img [ref=e243]
                  - text: Dress E-commerce
              - generic [ref=e245] [cursor=pointer]:
                - generic [ref=e246]: 
                - text: Add to cart
            - generic [ref=e247]:
              - heading [level=2] [ref=e248]: Rs. 1500
              - paragraph [ref=e249]: Stylish Dress
              - generic [ref=e250] [cursor=pointer]:
                - generic [ref=e251]: 
                - text: Add to cart
          - list [ref=e253]:
            - listitem [ref=e254]:
              - link [ref=e255] [cursor=pointer]:
                - /url: /product_details/4
                - generic [ref=e256]: 
                - text: View Product
        - generic [ref=e258]:
          - generic [ref=e259]:
            - generic [ref=e260]:
              - img [ref=e261]
              - heading [level=2] [ref=e262]: Rs. 600
              - paragraph [ref=e263]: Winter Top
              - generic [ref=e264] [cursor=pointer]:
                - generic [ref=e265]: 
                - text: Add to cart
            - generic [ref=e266]:
              - heading [level=2] [ref=e267]: Rs. 600
              - paragraph [ref=e268]: Winter Top
              - generic [ref=e269] [cursor=pointer]:
                - generic [ref=e270]: 
                - text: Add to cart
          - list [ref=e272]:
            - listitem [ref=e273]:
              - link [ref=e274] [cursor=pointer]:
                - /url: /product_details/5
                - generic [ref=e275]: 
                - text: View Product
        - generic [ref=e277]:
          - generic [ref=e278]:
            - generic [ref=e279]:
              - img [ref=e280]
              - heading [level=2] [ref=e281]: Rs. 400
              - paragraph [ref=e282]: Summer White Top
              - generic [ref=e283] [cursor=pointer]:
                - generic [ref=e284]: 
                - text: Add to cart
            - generic [ref=e285]:
              - heading [level=2] [ref=e286]: Rs. 400
              - paragraph [ref=e287]: Summer White Top
              - generic [ref=e288] [cursor=pointer]:
                - generic [ref=e289]: 
                - text: Add to cart
          - list [ref=e291]:
            - listitem [ref=e292]:
              - link [ref=e293] [cursor=pointer]:
                - /url: /product_details/6
                - generic [ref=e294]: 
                - text: View Product
        - generic [ref=e296]:
          - generic [ref=e297]:
            - generic [ref=e298]:
              - img [ref=e299]
              - heading [level=2] [ref=e300]: Rs. 1000
              - paragraph [ref=e301]: Madame Top For Women
              - generic [ref=e302] [cursor=pointer]:
                - generic [ref=e303]: 
                - text: Add to cart
            - generic [ref=e304]:
              - heading [level=2] [ref=e305]: Rs. 1000
              - paragraph [ref=e306]: Madame Top For Women
              - generic [ref=e307] [cursor=pointer]:
                - generic [ref=e308]: 
                - text: Add to cart
          - list [ref=e310]:
            - listitem [ref=e311]:
              - link [ref=e312] [cursor=pointer]:
                - /url: /product_details/7
                - generic [ref=e313]: 
                - text: View Product
        - generic [ref=e315]:
          - generic [ref=e316]:
            - generic [ref=e317]:
              - img [ref=e318]
              - heading [level=2] [ref=e319]: Rs. 700
              - paragraph [ref=e320]: Fancy Green Top
              - generic [ref=e321] [cursor=pointer]:
                - generic [ref=e322]: 
                - text: Add to cart
            - generic [ref=e323]:
              - heading [level=2] [ref=e324]: Rs. 700
              - paragraph [ref=e325]: Fancy Green Top
              - generic [ref=e326] [cursor=pointer]:
                - generic [ref=e327]: 
                - text: Add to cart
          - list [ref=e329]:
            - listitem [ref=e330]:
              - link [ref=e331] [cursor=pointer]:
                - /url: /product_details/8
                - generic [ref=e332]: 
                - text: View Product
        - generic [ref=e334]:
          - generic [ref=e335]:
            - generic [ref=e336]:
              - img [ref=e337]
              - heading [level=2] [ref=e338]: Rs. 499
              - paragraph [ref=e339]: Sleeves Printed Top - White
              - generic [ref=e340] [cursor=pointer]:
                - generic [ref=e341]: 
                - text: Add to cart
            - generic [ref=e342]:
              - heading [level=2] [ref=e343]: Rs. 499
              - paragraph [ref=e344]: Sleeves Printed Top - White
              - generic [ref=e345] [cursor=pointer]:
                - generic [ref=e346]: 
                - text: Add to cart
          - list [ref=e348]:
            - listitem [ref=e349]:
              - link [ref=e350] [cursor=pointer]:
                - /url: /product_details/11
                - generic [ref=e351]: 
                - text: View Product
        - generic [ref=e353]:
          - generic [ref=e354]:
            - generic [ref=e355]:
              - img [ref=e356]
              - heading [level=2] [ref=e357]: Rs. 359
              - paragraph [ref=e358]:
                - text: Half Sleeves Top Schiffli Detailing - Pink
                - link [ref=e359] [cursor=pointer]:
                  - img [ref=e361]
                  - text: Sleeved Tops Sales
              - generic [ref=e363] [cursor=pointer]:
                - generic [ref=e364]: 
                - text: Add to cart
            - generic [ref=e365]:
              - heading [level=2] [ref=e366]: Rs. 359
              - paragraph [ref=e367]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e368] [cursor=pointer]:
                - generic [ref=e369]: 
                - text: Add to cart
          - list [ref=e371]:
            - listitem [ref=e372]:
              - link [ref=e373] [cursor=pointer]:
                - /url: /product_details/12
                - generic [ref=e374]: 
                - text: View Product
        - generic [ref=e376]:
          - generic [ref=e377]:
            - generic [ref=e378]:
              - img [ref=e379]
              - heading [level=2] [ref=e380]: Rs. 278
              - paragraph [ref=e381]: Frozen Tops For Kids
              - generic [ref=e382] [cursor=pointer]:
                - generic [ref=e383]: 
                - text: Add to cart
            - generic [ref=e384]:
              - heading [level=2] [ref=e385]: Rs. 278
              - paragraph [ref=e386]: Frozen Tops For Kids
              - generic [ref=e387] [cursor=pointer]:
                - generic [ref=e388]: 
                - text: Add to cart
          - list [ref=e390]:
            - listitem [ref=e391]:
              - link [ref=e392] [cursor=pointer]:
                - /url: /product_details/13
                - generic [ref=e393]: 
                - text: View Product
        - generic [ref=e395]:
          - generic [ref=e396]:
            - generic [ref=e397]:
              - img [ref=e398]
              - heading [level=2] [ref=e399]: Rs. 679
              - paragraph [ref=e400]: Full Sleeves Top Cherry - Pink
              - generic [ref=e401] [cursor=pointer]:
                - generic [ref=e402]: 
                - text: Add to cart
            - generic [ref=e403]:
              - heading [level=2] [ref=e404]: Rs. 679
              - paragraph [ref=e405]: Full Sleeves Top Cherry - Pink
              - generic [ref=e406] [cursor=pointer]:
                - generic [ref=e407]: 
                - text: Add to cart
          - list [ref=e409]:
            - listitem [ref=e410]:
              - link [ref=e411] [cursor=pointer]:
                - /url: /product_details/14
                - generic [ref=e412]: 
                - text: View Product
        - generic [ref=e414]:
          - generic [ref=e415]:
            - generic [ref=e416]:
              - img [ref=e417]
              - heading [level=2] [ref=e418]: Rs. 315
              - paragraph [ref=e419]: Printed Off Shoulder Top - White
              - generic [ref=e420] [cursor=pointer]:
                - generic [ref=e421]: 
                - text: Add to cart
            - generic [ref=e422]:
              - heading [level=2] [ref=e423]: Rs. 315
              - paragraph [ref=e424]: Printed Off Shoulder Top - White
              - generic [ref=e425] [cursor=pointer]:
                - generic [ref=e426]: 
                - text: Add to cart
          - list [ref=e428]:
            - listitem [ref=e429]:
              - link [ref=e430] [cursor=pointer]:
                - /url: /product_details/15
                - generic [ref=e431]: 
                - text: View Product
        - generic [ref=e433]:
          - generic [ref=e434]:
            - generic [ref=e435]:
              - img [ref=e436]
              - heading [level=2] [ref=e437]: Rs. 478
              - paragraph [ref=e438]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e439] [cursor=pointer]:
                - generic [ref=e440]: 
                - text: Add to cart
            - generic [ref=e441]:
              - heading [level=2] [ref=e442]: Rs. 478
              - paragraph [ref=e443]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e444] [cursor=pointer]:
                - generic [ref=e445]: 
                - text: Add to cart
          - list [ref=e447]:
            - listitem [ref=e448]:
              - link [ref=e449] [cursor=pointer]:
                - /url: /product_details/16
                - generic [ref=e450]: 
                - text: View Product
        - generic [ref=e452]:
          - generic [ref=e453]:
            - generic [ref=e454]:
              - img [ref=e455]
              - heading [level=2] [ref=e456]: Rs. 1200
              - paragraph [ref=e457]: Little Girls Mr. Panda Shirt
              - generic [ref=e458] [cursor=pointer]:
                - generic [ref=e459]: 
                - text: Add to cart
            - generic [ref=e460]:
              - heading [level=2] [ref=e461]: Rs. 1200
              - paragraph [ref=e462]: Little Girls Mr. Panda Shirt
              - generic [ref=e463] [cursor=pointer]:
                - generic [ref=e464]: 
                - text: Add to cart
          - list [ref=e466]:
            - listitem [ref=e467]:
              - link [ref=e468] [cursor=pointer]:
                - /url: /product_details/18
                - generic [ref=e469]: 
                - text: View Product
        - generic [ref=e471]:
          - generic [ref=e472]:
            - generic [ref=e473]:
              - img [ref=e474]
              - heading [level=2] [ref=e475]: Rs. 1050
              - paragraph [ref=e476]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e477] [cursor=pointer]:
                - generic [ref=e478]: 
                - text: Add to cart
            - generic [ref=e479]:
              - heading [level=2] [ref=e480]: Rs. 1050
              - paragraph [ref=e481]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e482] [cursor=pointer]:
                - generic [ref=e483]: 
                - text: Add to cart
          - list [ref=e485]:
            - listitem [ref=e486]:
              - link [ref=e487] [cursor=pointer]:
                - /url: /product_details/19
                - generic [ref=e488]: 
                - text: View Product
        - generic [ref=e490]:
          - generic [ref=e491]:
            - generic [ref=e492]:
              - img [ref=e493]
              - heading [level=2] [ref=e494]: Rs. 1190
              - paragraph [ref=e495]: Cotton Mull Embroidered Dress
              - generic [ref=e496] [cursor=pointer]:
                - generic [ref=e497]: 
                - text: Add to cart
            - generic [ref=e498]:
              - heading [level=2] [ref=e499]: Rs. 1190
              - paragraph [ref=e500]: Cotton Mull Embroidered Dress
              - generic [ref=e501] [cursor=pointer]:
                - generic [ref=e502]: 
                - text: Add to cart
          - list [ref=e504]:
            - listitem [ref=e505]:
              - link [ref=e506] [cursor=pointer]:
                - /url: /product_details/20
                - generic [ref=e507]: 
                - text: View Product
        - generic [ref=e509]:
          - generic [ref=e510]:
            - generic [ref=e511]:
              - img [ref=e512]
              - heading [level=2] [ref=e513]: Rs. 1530
              - paragraph [ref=e514]: Blue Cotton Indie Mickey Dress
              - generic [ref=e515] [cursor=pointer]:
                - generic [ref=e516]: 
                - text: Add to cart
            - generic [ref=e517]:
              - heading [level=2] [ref=e518]: Rs. 1530
              - paragraph [ref=e519]: Blue Cotton Indie Mickey Dress
              - generic [ref=e520] [cursor=pointer]:
                - generic [ref=e521]: 
                - text: Add to cart
          - list [ref=e523]:
            - listitem [ref=e524]:
              - link [ref=e525] [cursor=pointer]:
                - /url: /product_details/21
                - generic [ref=e526]: 
                - text: View Product
        - generic [ref=e528]:
          - generic [ref=e529]:
            - generic [ref=e530]:
              - img [ref=e531]
              - heading [level=2] [ref=e532]: Rs. 1600
              - paragraph [ref=e533]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e534] [cursor=pointer]:
                - generic [ref=e535]: 
                - text: Add to cart
            - generic [ref=e536]:
              - heading [level=2] [ref=e537]: Rs. 1600
              - paragraph [ref=e538]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e539] [cursor=pointer]:
                - generic [ref=e540]: 
                - text: Add to cart
          - list [ref=e542]:
            - listitem [ref=e543]:
              - link [ref=e544] [cursor=pointer]:
                - /url: /product_details/22
                - generic [ref=e545]: 
                - text: View Product
        - generic [ref=e547]:
          - generic [ref=e548]:
            - generic [ref=e549]:
              - img [ref=e550]
              - heading [level=2] [ref=e551]: Rs. 1100
              - paragraph [ref=e552]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e553] [cursor=pointer]:
                - generic [ref=e554]: 
                - text: Add to cart
            - generic [ref=e555]:
              - heading [level=2] [ref=e556]: Rs. 1100
              - paragraph [ref=e557]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e558] [cursor=pointer]:
                - generic [ref=e559]: 
                - text: Add to cart
          - list [ref=e561]:
            - listitem [ref=e562]:
              - link [ref=e563] [cursor=pointer]:
                - /url: /product_details/23
                - generic [ref=e564]: 
                - text: View Product
        - generic [ref=e566]:
          - generic [ref=e567]:
            - generic [ref=e568]:
              - img [ref=e569]
              - heading [level=2] [ref=e570]: Rs. 849
              - paragraph [ref=e571]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e572] [cursor=pointer]:
                - generic [ref=e573]: 
                - text: Add to cart
            - generic [ref=e574]:
              - heading [level=2] [ref=e575]: Rs. 849
              - paragraph [ref=e576]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e577] [cursor=pointer]:
                - generic [ref=e578]: 
                - text: Add to cart
          - list [ref=e580]:
            - listitem [ref=e581]:
              - link [ref=e582] [cursor=pointer]:
                - /url: /product_details/24
                - generic [ref=e583]: 
                - text: View Product
        - generic [ref=e585]:
          - generic [ref=e586]:
            - generic [ref=e587]:
              - img [ref=e588]
              - heading [level=2] [ref=e589]: Rs. 1299
              - paragraph [ref=e590]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e591] [cursor=pointer]:
                - generic [ref=e592]: 
                - text: Add to cart
            - generic [ref=e593]:
              - heading [level=2] [ref=e594]: Rs. 1299
              - paragraph [ref=e595]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e596] [cursor=pointer]:
                - generic [ref=e597]: 
                - text: Add to cart
          - list [ref=e599]:
            - listitem [ref=e600]:
              - link [ref=e601] [cursor=pointer]:
                - /url: /product_details/28
                - generic [ref=e602]: 
                - text: View Product
        - generic [ref=e604]:
          - generic [ref=e605]:
            - generic [ref=e606]:
              - img [ref=e607]
              - heading [level=2] [ref=e608]: Rs. 1000
              - paragraph [ref=e609]: Green Side Placket Detail T-Shirt
              - generic [ref=e610] [cursor=pointer]:
                - generic [ref=e611]: 
                - text: Add to cart
            - generic [ref=e612]:
              - heading [level=2] [ref=e613]: Rs. 1000
              - paragraph [ref=e614]: Green Side Placket Detail T-Shirt
              - generic [ref=e615] [cursor=pointer]:
                - generic [ref=e616]: 
                - text: Add to cart
          - list [ref=e618]:
            - listitem [ref=e619]:
              - link [ref=e620] [cursor=pointer]:
                - /url: /product_details/29
                - generic [ref=e621]: 
                - text: View Product
        - generic [ref=e623]:
          - generic [ref=e624]:
            - generic [ref=e625]:
              - img [ref=e626]
              - heading [level=2] [ref=e627]: Rs. 1500
              - paragraph [ref=e628]: Premium Polo T-Shirts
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
> 62 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
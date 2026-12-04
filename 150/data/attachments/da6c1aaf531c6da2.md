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
        - generic [ref=e75]:
          - insertion [ref=e77]:
            - generic [ref=e80]:
              - heading [level=2] [ref=e82]: Discover more
              - link [ref=e83] [cursor=pointer]:
                - generic [ref=e84]: Automation skills training
                - img [ref=e86]
              - link [ref=e88] [cursor=pointer]:
                - generic [ref=e89]: Beginner automation tutorials
                - img [ref=e91]
              - link [ref=e93] [cursor=pointer]:
                - generic [ref=e94]: Advanced automation courses
                - img [ref=e96]
              - link [ref=e98] [cursor=pointer]:
                - generic [ref=e99]: Test automation tools
                - img [ref=e101]
              - link [ref=e103] [cursor=pointer]:
                - generic [ref=e104]: Automation practice platform
                - img [ref=e106]
              - link [ref=e108] [cursor=pointer]:
                - generic [ref=e109]: Software testing services
                - img [ref=e111]
              - link [ref=e113] [cursor=pointer]:
                - generic [ref=e114]: Source Robotics
                - img [ref=e116]
              - link [ref=e118] [cursor=pointer]:
                - generic [ref=e119]: QA engineer training
                - img [ref=e121]
          - heading [level=4] [ref=e123]:
            - link [ref=e124] [cursor=pointer]:
              - /url: "#Men"
              - generic [ref=e126]: 
              - text: Men
        - heading [level=4] [ref=e129]:
          - link [ref=e130] [cursor=pointer]:
            - /url: "#Kids"
            - generic [ref=e132]: 
            - text: Kids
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
              - link [ref=e203] [cursor=pointer]:
                - /url: /product_details/2
                - generic [ref=e204]: 
                - text: View Product
        - generic [ref=e206]:
          - generic [ref=e207]:
            - generic [ref=e208]:
              - img [ref=e209]
              - heading [level=2] [ref=e210]: Rs. 1000
              - paragraph [ref=e211]:
                - text: Sleeveless Dress
                - link [ref=e212] [cursor=pointer]:
                  - img [ref=e214]
                  - text: Dress designs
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
                  - text: Dress designs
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
              - paragraph [ref=e352]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e353] [cursor=pointer]:
                - generic [ref=e354]: 
                - text: Add to cart
            - generic [ref=e355]:
              - heading [level=2] [ref=e356]: Rs. 359
              - paragraph [ref=e357]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e358] [cursor=pointer]:
                - generic [ref=e359]: 
                - text: Add to cart
          - list [ref=e361]:
            - listitem [ref=e362]:
              - link [ref=e363] [cursor=pointer]:
                - /url: /product_details/12
                - generic [ref=e364]: 
                - text: View Product
        - generic [ref=e366]:
          - generic [ref=e367]:
            - generic [ref=e368]:
              - img [ref=e369]
              - heading [level=2] [ref=e370]: Rs. 278
              - paragraph [ref=e371]: Frozen Tops For Kids
              - generic [ref=e372] [cursor=pointer]:
                - generic [ref=e373]: 
                - text: Add to cart
            - generic [ref=e374]:
              - heading [level=2] [ref=e375]: Rs. 278
              - paragraph [ref=e376]: Frozen Tops For Kids
              - generic [ref=e377] [cursor=pointer]:
                - generic [ref=e378]: 
                - text: Add to cart
          - list [ref=e380]:
            - listitem [ref=e381]:
              - link [ref=e382] [cursor=pointer]:
                - /url: /product_details/13
                - generic [ref=e383]: 
                - text: View Product
        - generic [ref=e385]:
          - generic [ref=e386]:
            - generic [ref=e387]:
              - img [ref=e388]
              - heading [level=2] [ref=e389]: Rs. 679
              - paragraph [ref=e390]: Full Sleeves Top Cherry - Pink
              - generic [ref=e391] [cursor=pointer]:
                - generic [ref=e392]: 
                - text: Add to cart
            - generic [ref=e393]:
              - heading [level=2] [ref=e394]: Rs. 679
              - paragraph [ref=e395]: Full Sleeves Top Cherry - Pink
              - generic [ref=e396] [cursor=pointer]:
                - generic [ref=e397]: 
                - text: Add to cart
          - list [ref=e399]:
            - listitem [ref=e400]:
              - link [ref=e401] [cursor=pointer]:
                - /url: /product_details/14
                - generic [ref=e402]: 
                - text: View Product
        - generic [ref=e404]:
          - generic [ref=e405]:
            - generic [ref=e406]:
              - img [ref=e407]
              - heading [level=2] [ref=e408]: Rs. 315
              - paragraph [ref=e409]: Printed Off Shoulder Top - White
              - generic [ref=e410] [cursor=pointer]:
                - generic [ref=e411]: 
                - text: Add to cart
            - generic [ref=e412]:
              - heading [level=2] [ref=e413]: Rs. 315
              - paragraph [ref=e414]: Printed Off Shoulder Top - White
              - generic [ref=e415] [cursor=pointer]:
                - generic [ref=e416]: 
                - text: Add to cart
          - list [ref=e418]:
            - listitem [ref=e419]:
              - link [ref=e420] [cursor=pointer]:
                - /url: /product_details/15
                - generic [ref=e421]: 
                - text: View Product
        - generic [ref=e423]:
          - generic [ref=e424]:
            - generic [ref=e425]:
              - img [ref=e426]
              - heading [level=2] [ref=e427]: Rs. 478
              - paragraph [ref=e428]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e429] [cursor=pointer]:
                - generic [ref=e430]: 
                - text: Add to cart
            - generic [ref=e431]:
              - heading [level=2] [ref=e432]: Rs. 478
              - paragraph [ref=e433]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e434] [cursor=pointer]:
                - generic [ref=e435]: 
                - text: Add to cart
          - list [ref=e437]:
            - listitem [ref=e438]:
              - link [ref=e439] [cursor=pointer]:
                - /url: /product_details/16
                - generic [ref=e440]: 
                - text: View Product
        - generic [ref=e442]:
          - generic [ref=e443]:
            - generic [ref=e444]:
              - img [ref=e445]
              - heading [level=2] [ref=e446]: Rs. 1200
              - paragraph [ref=e447]: Little Girls Mr. Panda Shirt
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
  - contentinfo [ref=e862]:
    - generic [ref=e867]:
      - heading [level=2] [ref=e868]: Subscription
      - generic [ref=e869]:
        - textbox [ref=e870]:
          - /placeholder: Your email address
        - button [ref=e871] [cursor=pointer]:
          - generic [ref=e872]: 
        - paragraph [ref=e873]: Get the most recent updates from our site and be updated your self...
    - generic [ref=e874]:
      - insertion [ref=e876]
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
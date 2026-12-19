# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Navigate to products page
- Location: tests/ui/products.spec.ts:4:5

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
  - generic [ref=e40]:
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
    - insertion [ref=e62]:
      - generic [ref=e65]:
        - heading [level=2] [ref=e67]: Discover more
        - link [ref=e68] [cursor=pointer]:
          - generic [ref=e69]: Software Testing Tutorials
          - img [ref=e71]
        - link [ref=e73] [cursor=pointer]:
          - generic [ref=e74]: API Testing Tools
          - img [ref=e76]
        - link [ref=e78] [cursor=pointer]:
          - generic [ref=e79]: API Testing Practice
          - img [ref=e81]
  - generic [ref=e85]:
    - generic [ref=e87]:
      - heading [level=2] [ref=e88]: Category
      - generic [ref=e89]:
        - heading [level=4] [ref=e92]:
          - link [ref=e93] [cursor=pointer]:
            - /url: "#Women"
            - generic [ref=e95]: 
            - text: Women
        - heading [level=4] [ref=e98]:
          - link [ref=e99] [cursor=pointer]:
            - /url: "#Men"
            - generic [ref=e101]: 
            - text: Men
        - heading [level=4] [ref=e104]:
          - link [ref=e105] [cursor=pointer]:
            - /url: "#Kids"
            - generic [ref=e107]: 
            - text: Kids
      - generic [ref=e108]:
        - heading [level=2] [ref=e109]: Brands
        - list [ref=e111]:
          - listitem [ref=e112]:
            - link [ref=e113] [cursor=pointer]:
              - /url: /brand_products/Polo
              - generic [ref=e114]: (6)
              - text: Polo
          - listitem [ref=e115]:
            - link [ref=e116] [cursor=pointer]:
              - /url: /brand_products/H&M
              - generic [ref=e117]: (5)
              - text: H&M
          - listitem [ref=e118]:
            - link [ref=e119] [cursor=pointer]:
              - /url: /brand_products/Madame
              - generic [ref=e120]: (5)
              - text: Madame
          - listitem [ref=e121]:
            - link [ref=e122] [cursor=pointer]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e123]: (3)
              - text: Mast & Harbour
          - listitem [ref=e124]:
            - link [ref=e125] [cursor=pointer]:
              - /url: /brand_products/Babyhug
              - generic [ref=e126]: (4)
              - text: Babyhug
          - listitem [ref=e127]:
            - link [ref=e128] [cursor=pointer]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e129]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e130]:
            - link [ref=e131] [cursor=pointer]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e132]: (3)
              - text: Kookie Kids
          - listitem [ref=e133]:
            - link [ref=e134] [cursor=pointer]:
              - /url: /brand_products/Biba
              - generic [ref=e135]: (5)
              - text: Biba
    - generic [ref=e136]:
      - generic [ref=e137]:
        - heading [level=2] [ref=e138]: Features Items
        - generic [ref=e140]:
          - generic [ref=e141]:
            - generic [ref=e142]:
              - img [ref=e143]
              - heading [level=2] [ref=e144]: Rs. 500
              - paragraph [ref=e145]: Blue Top
              - generic [ref=e146] [cursor=pointer]:
                - generic [ref=e147]: 
                - text: Add to cart
            - generic [ref=e148]:
              - heading [level=2] [ref=e149]: Rs. 500
              - paragraph [ref=e150]: Blue Top
              - generic [ref=e151] [cursor=pointer]:
                - generic [ref=e152]: 
                - text: Add to cart
          - list [ref=e154]:
            - listitem [ref=e155]:
              - link [ref=e156] [cursor=pointer]:
                - /url: /product_details/1
                - generic [ref=e157]: 
                - text: View Product
        - generic [ref=e159]:
          - generic [ref=e160]:
            - generic [ref=e161]:
              - img [ref=e162]
              - heading [level=2] [ref=e163]: Rs. 400
              - paragraph [ref=e164]:
                - text: Men
                - link [ref=e165] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e166]
                  - text: Tshirt
                - link [ref=e168] [cursor=pointer]:
                  - img [ref=e170]
                  - text: T-Shirt E-commerce
              - generic [ref=e172] [cursor=pointer]:
                - generic [ref=e173]: 
                - text: Add to cart
            - generic [ref=e174]:
              - heading [level=2] [ref=e175]: Rs. 400
              - paragraph [ref=e176]: Men Tshirt
              - generic [ref=e177] [cursor=pointer]:
                - generic [ref=e178]: 
                - text: Add to cart
          - list [ref=e180]:
            - listitem [ref=e181]:
              - link [ref=e182] [cursor=pointer]:
                - /url: /product_details/2
                - generic [ref=e183]: 
                - text: View Product
        - generic [ref=e185]:
          - generic [ref=e186]:
            - generic [ref=e187]:
              - img [ref=e188]
              - heading [level=2] [ref=e189]: Rs. 1000
              - paragraph [ref=e190]: Sleeveless Dress
              - generic [ref=e191] [cursor=pointer]:
                - generic [ref=e192]: 
                - text: Add to cart
            - generic [ref=e193]:
              - heading [level=2] [ref=e194]: Rs. 1000
              - paragraph [ref=e195]: Sleeveless Dress
              - generic [ref=e196] [cursor=pointer]:
                - generic [ref=e197]: 
                - text: Add to cart
          - list [ref=e199]:
            - listitem [ref=e200]:
              - link [ref=e201] [cursor=pointer]:
                - /url: /product_details/3
                - generic [ref=e202]: 
                - text: View Product
        - generic [ref=e204]:
          - generic [ref=e205]:
            - generic [ref=e206]:
              - img [ref=e207]
              - heading [level=2] [ref=e208]: Rs. 1500
              - paragraph [ref=e209]:
                - text: Stylish Dress
                - link [ref=e210] [cursor=pointer]:
                  - img [ref=e212]
                  - text: Dress E-commerce
              - generic [ref=e214] [cursor=pointer]:
                - generic [ref=e215]: 
                - text: Add to cart
            - generic [ref=e216]:
              - heading [level=2] [ref=e217]: Rs. 1500
              - paragraph [ref=e218]: Stylish Dress
              - generic [ref=e219] [cursor=pointer]:
                - generic [ref=e220]: 
                - text: Add to cart
          - list [ref=e222]:
            - listitem [ref=e223]:
              - link [ref=e224] [cursor=pointer]:
                - /url: /product_details/4
                - generic [ref=e225]: 
                - text: View Product
        - generic [ref=e227]:
          - generic [ref=e228]:
            - generic [ref=e229]:
              - img [ref=e230]
              - heading [level=2] [ref=e231]: Rs. 600
              - paragraph [ref=e232]: Winter Top
              - generic [ref=e233] [cursor=pointer]:
                - generic [ref=e234]: 
                - text: Add to cart
            - generic [ref=e235]:
              - heading [level=2] [ref=e236]: Rs. 600
              - paragraph [ref=e237]: Winter Top
              - generic [ref=e238] [cursor=pointer]:
                - generic [ref=e239]: 
                - text: Add to cart
          - list [ref=e241]:
            - listitem [ref=e242]:
              - link [ref=e243] [cursor=pointer]:
                - /url: /product_details/5
                - generic [ref=e244]: 
                - text: View Product
        - generic [ref=e246]:
          - generic [ref=e247]:
            - generic [ref=e248]:
              - img [ref=e249]
              - heading [level=2] [ref=e250]: Rs. 400
              - paragraph [ref=e251]: Summer White Top
              - generic [ref=e252] [cursor=pointer]:
                - generic [ref=e253]: 
                - text: Add to cart
            - generic [ref=e254]:
              - heading [level=2] [ref=e255]: Rs. 400
              - paragraph [ref=e256]: Summer White Top
              - generic [ref=e257] [cursor=pointer]:
                - generic [ref=e258]: 
                - text: Add to cart
          - list [ref=e260]:
            - listitem [ref=e261]:
              - link [ref=e262] [cursor=pointer]:
                - /url: /product_details/6
                - generic [ref=e263]: 
                - text: View Product
        - generic [ref=e265]:
          - generic [ref=e266]:
            - generic [ref=e267]:
              - img [ref=e268]
              - heading [level=2] [ref=e269]: Rs. 1000
              - paragraph [ref=e270]: Madame Top For Women
              - generic [ref=e271] [cursor=pointer]:
                - generic [ref=e272]: 
                - text: Add to cart
            - generic [ref=e273]:
              - heading [level=2] [ref=e274]: Rs. 1000
              - paragraph [ref=e275]: Madame Top For Women
              - generic [ref=e276] [cursor=pointer]:
                - generic [ref=e277]: 
                - text: Add to cart
          - list [ref=e279]:
            - listitem [ref=e280]:
              - link [ref=e281] [cursor=pointer]:
                - /url: /product_details/7
                - generic [ref=e282]: 
                - text: View Product
        - generic [ref=e284]:
          - generic [ref=e285]:
            - generic [ref=e286]:
              - img [ref=e287]
              - heading [level=2] [ref=e288]: Rs. 700
              - paragraph [ref=e289]: Fancy Green Top
              - generic [ref=e290] [cursor=pointer]:
                - generic [ref=e291]: 
                - text: Add to cart
            - generic [ref=e292]:
              - heading [level=2] [ref=e293]: Rs. 700
              - paragraph [ref=e294]: Fancy Green Top
              - generic [ref=e295] [cursor=pointer]:
                - generic [ref=e296]: 
                - text: Add to cart
          - list [ref=e298]:
            - listitem [ref=e299]:
              - link [ref=e300] [cursor=pointer]:
                - /url: /product_details/8
                - generic [ref=e301]: 
                - text: View Product
        - generic [ref=e303]:
          - generic [ref=e304]:
            - generic [ref=e305]:
              - img [ref=e306]
              - heading [level=2] [ref=e307]: Rs. 499
              - paragraph [ref=e308]: Sleeves Printed Top - White
              - generic [ref=e309] [cursor=pointer]:
                - generic [ref=e310]: 
                - text: Add to cart
            - generic [ref=e311]:
              - heading [level=2] [ref=e312]: Rs. 499
              - paragraph [ref=e313]: Sleeves Printed Top - White
              - generic [ref=e314] [cursor=pointer]:
                - generic [ref=e315]: 
                - text: Add to cart
          - list [ref=e317]:
            - listitem [ref=e318]:
              - link [ref=e319] [cursor=pointer]:
                - /url: /product_details/11
                - generic [ref=e320]: 
                - text: View Product
        - generic [ref=e322]:
          - generic [ref=e323]:
            - generic [ref=e324]:
              - img [ref=e325]
              - heading [level=2] [ref=e326]: Rs. 359
              - paragraph [ref=e327]:
                - text: Half Sleeves Top Schiffli Detailing - Pink
                - link [ref=e328] [cursor=pointer]:
                  - img [ref=e330]
                  - text: Sleeved Tops Sales
              - generic [ref=e332] [cursor=pointer]:
                - generic [ref=e333]: 
                - text: Add to cart
            - generic [ref=e334]:
              - heading [level=2] [ref=e335]: Rs. 359
              - paragraph [ref=e336]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e337] [cursor=pointer]:
                - generic [ref=e338]: 
                - text: Add to cart
          - list [ref=e340]:
            - listitem [ref=e341]:
              - link [ref=e342] [cursor=pointer]:
                - /url: /product_details/12
                - generic [ref=e343]: 
                - text: View Product
        - generic [ref=e345]:
          - generic [ref=e346]:
            - generic [ref=e347]:
              - img [ref=e348]
              - heading [level=2] [ref=e349]: Rs. 278
              - paragraph [ref=e350]: Frozen Tops For Kids
              - generic [ref=e351] [cursor=pointer]:
                - generic [ref=e352]: 
                - text: Add to cart
            - generic [ref=e353]:
              - heading [level=2] [ref=e354]: Rs. 278
              - paragraph [ref=e355]: Frozen Tops For Kids
              - generic [ref=e356] [cursor=pointer]:
                - generic [ref=e357]: 
                - text: Add to cart
          - list [ref=e359]:
            - listitem [ref=e360]:
              - link [ref=e361] [cursor=pointer]:
                - /url: /product_details/13
                - generic [ref=e362]: 
                - text: View Product
        - generic [ref=e364]:
          - generic [ref=e365]:
            - generic [ref=e366]:
              - img [ref=e367]
              - heading [level=2] [ref=e368]: Rs. 679
              - paragraph [ref=e369]: Full Sleeves Top Cherry - Pink
              - generic [ref=e370] [cursor=pointer]:
                - generic [ref=e371]: 
                - text: Add to cart
            - generic [ref=e372]:
              - heading [level=2] [ref=e373]: Rs. 679
              - paragraph [ref=e374]: Full Sleeves Top Cherry - Pink
              - generic [ref=e375] [cursor=pointer]:
                - generic [ref=e376]: 
                - text: Add to cart
          - list [ref=e378]:
            - listitem [ref=e379]:
              - link [ref=e380] [cursor=pointer]:
                - /url: /product_details/14
                - generic [ref=e381]: 
                - text: View Product
        - generic [ref=e383]:
          - generic [ref=e384]:
            - generic [ref=e385]:
              - img [ref=e386]
              - heading [level=2] [ref=e387]: Rs. 315
              - paragraph [ref=e388]: Printed Off Shoulder Top - White
              - generic [ref=e389] [cursor=pointer]:
                - generic [ref=e390]: 
                - text: Add to cart
            - generic [ref=e391]:
              - heading [level=2] [ref=e392]: Rs. 315
              - paragraph [ref=e393]: Printed Off Shoulder Top - White
              - generic [ref=e394] [cursor=pointer]:
                - generic [ref=e395]: 
                - text: Add to cart
          - list [ref=e397]:
            - listitem [ref=e398]:
              - link [ref=e399] [cursor=pointer]:
                - /url: /product_details/15
                - generic [ref=e400]: 
                - text: View Product
        - generic [ref=e402]:
          - generic [ref=e403]:
            - generic [ref=e404]:
              - img [ref=e405]
              - heading [level=2] [ref=e406]: Rs. 478
              - paragraph [ref=e407]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e408] [cursor=pointer]:
                - generic [ref=e409]: 
                - text: Add to cart
            - generic [ref=e410]:
              - heading [level=2] [ref=e411]: Rs. 478
              - paragraph [ref=e412]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e413] [cursor=pointer]:
                - generic [ref=e414]: 
                - text: Add to cart
          - list [ref=e416]:
            - listitem [ref=e417]:
              - link [ref=e418] [cursor=pointer]:
                - /url: /product_details/16
                - generic [ref=e419]: 
                - text: View Product
        - generic [ref=e421]:
          - generic [ref=e422]:
            - generic [ref=e423]:
              - img [ref=e424]
              - heading [level=2] [ref=e425]: Rs. 1200
              - paragraph [ref=e426]: Little Girls Mr. Panda Shirt
              - generic [ref=e427] [cursor=pointer]:
                - generic [ref=e428]: 
                - text: Add to cart
            - generic [ref=e429]:
              - heading [level=2] [ref=e430]: Rs. 1200
              - paragraph [ref=e431]: Little Girls Mr. Panda Shirt
              - generic [ref=e432] [cursor=pointer]:
                - generic [ref=e433]: 
                - text: Add to cart
          - list [ref=e435]:
            - listitem [ref=e436]:
              - link [ref=e437] [cursor=pointer]:
                - /url: /product_details/18
                - generic [ref=e438]: 
                - text: View Product
        - generic [ref=e440]:
          - generic [ref=e441]:
            - generic [ref=e442]:
              - img [ref=e443]
              - heading [level=2] [ref=e444]: Rs. 1050
              - paragraph [ref=e445]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e446] [cursor=pointer]:
                - generic [ref=e447]: 
                - text: Add to cart
            - generic [ref=e448]:
              - heading [level=2] [ref=e449]: Rs. 1050
              - paragraph [ref=e450]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e451] [cursor=pointer]:
                - generic [ref=e452]: 
                - text: Add to cart
          - list [ref=e454]:
            - listitem [ref=e455]:
              - link [ref=e456] [cursor=pointer]:
                - /url: /product_details/19
                - generic [ref=e457]: 
                - text: View Product
        - generic [ref=e459]:
          - generic [ref=e460]:
            - generic [ref=e461]:
              - img [ref=e462]
              - heading [level=2] [ref=e463]: Rs. 1190
              - paragraph [ref=e464]: Cotton Mull Embroidered Dress
              - generic [ref=e465] [cursor=pointer]:
                - generic [ref=e466]: 
                - text: Add to cart
            - generic [ref=e467]:
              - heading [level=2] [ref=e468]: Rs. 1190
              - paragraph [ref=e469]: Cotton Mull Embroidered Dress
              - generic [ref=e470] [cursor=pointer]:
                - generic [ref=e471]: 
                - text: Add to cart
          - list [ref=e473]:
            - listitem [ref=e474]:
              - link [ref=e475] [cursor=pointer]:
                - /url: /product_details/20
                - generic [ref=e476]: 
                - text: View Product
        - generic [ref=e478]:
          - generic [ref=e479]:
            - generic [ref=e480]:
              - img [ref=e481]
              - heading [level=2] [ref=e482]: Rs. 1530
              - paragraph [ref=e483]: Blue Cotton Indie Mickey Dress
              - generic [ref=e484] [cursor=pointer]:
                - generic [ref=e485]: 
                - text: Add to cart
            - generic [ref=e486]:
              - heading [level=2] [ref=e487]: Rs. 1530
              - paragraph [ref=e488]: Blue Cotton Indie Mickey Dress
              - generic [ref=e489] [cursor=pointer]:
                - generic [ref=e490]: 
                - text: Add to cart
          - list [ref=e492]:
            - listitem [ref=e493]:
              - link [ref=e494] [cursor=pointer]:
                - /url: /product_details/21
                - generic [ref=e495]: 
                - text: View Product
        - generic [ref=e497]:
          - generic [ref=e498]:
            - generic [ref=e499]:
              - img [ref=e500]
              - heading [level=2] [ref=e501]: Rs. 1600
              - paragraph [ref=e502]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e503] [cursor=pointer]:
                - generic [ref=e504]: 
                - text: Add to cart
            - generic [ref=e505]:
              - heading [level=2] [ref=e506]: Rs. 1600
              - paragraph [ref=e507]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e508] [cursor=pointer]:
                - generic [ref=e509]: 
                - text: Add to cart
          - list [ref=e511]:
            - listitem [ref=e512]:
              - link [ref=e513] [cursor=pointer]:
                - /url: /product_details/22
                - generic [ref=e514]: 
                - text: View Product
        - generic [ref=e516]:
          - generic [ref=e517]:
            - generic [ref=e518]:
              - img [ref=e519]
              - heading [level=2] [ref=e520]: Rs. 1100
              - paragraph [ref=e521]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e522] [cursor=pointer]:
                - generic [ref=e523]: 
                - text: Add to cart
            - generic [ref=e524]:
              - heading [level=2] [ref=e525]: Rs. 1100
              - paragraph [ref=e526]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e527] [cursor=pointer]:
                - generic [ref=e528]: 
                - text: Add to cart
          - list [ref=e530]:
            - listitem [ref=e531]:
              - link [ref=e532] [cursor=pointer]:
                - /url: /product_details/23
                - generic [ref=e533]: 
                - text: View Product
        - generic [ref=e535]:
          - generic [ref=e536]:
            - generic [ref=e537]:
              - img [ref=e538]
              - heading [level=2] [ref=e539]: Rs. 849
              - paragraph [ref=e540]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e541] [cursor=pointer]:
                - generic [ref=e542]: 
                - text: Add to cart
            - generic [ref=e543]:
              - heading [level=2] [ref=e544]: Rs. 849
              - paragraph [ref=e545]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e546] [cursor=pointer]:
                - generic [ref=e547]: 
                - text: Add to cart
          - list [ref=e549]:
            - listitem [ref=e550]:
              - link [ref=e551] [cursor=pointer]:
                - /url: /product_details/24
                - generic [ref=e552]: 
                - text: View Product
        - generic [ref=e554]:
          - generic [ref=e555]:
            - generic [ref=e556]:
              - img [ref=e557]
              - heading [level=2] [ref=e558]: Rs. 1299
              - paragraph [ref=e559]:
                - text: Pure Cotton V-Neck
                - link [ref=e560] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e561]
                  - text: T-Shirt
              - generic [ref=e563] [cursor=pointer]:
                - generic [ref=e564]: 
                - text: Add to cart
            - generic [ref=e565]:
              - heading [level=2] [ref=e566]: Rs. 1299
              - paragraph [ref=e567]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e568] [cursor=pointer]:
                - generic [ref=e569]: 
                - text: Add to cart
          - list [ref=e571]:
            - listitem [ref=e572]:
              - link [ref=e573] [cursor=pointer]:
                - /url: /product_details/28
                - generic [ref=e574]: 
                - text: View Product
        - generic [ref=e576]:
          - generic [ref=e577]:
            - generic [ref=e578]:
              - img [ref=e579]
              - heading [level=2] [ref=e580]: Rs. 1000
              - paragraph [ref=e581]: Green Side Placket Detail T-Shirt
              - generic [ref=e582] [cursor=pointer]:
                - generic [ref=e583]: 
                - text: Add to cart
            - generic [ref=e584]:
              - heading [level=2] [ref=e585]: Rs. 1000
              - paragraph [ref=e586]: Green Side Placket Detail T-Shirt
              - generic [ref=e587] [cursor=pointer]:
                - generic [ref=e588]: 
                - text: Add to cart
          - list [ref=e590]:
            - listitem [ref=e591]:
              - link [ref=e592] [cursor=pointer]:
                - /url: /product_details/29
                - generic [ref=e593]: 
                - text: View Product
        - generic [ref=e595]:
          - generic [ref=e596]:
            - generic [ref=e597]:
              - img [ref=e598]
              - heading [level=2] [ref=e599]: Rs. 1500
              - paragraph [ref=e600]:
                - text: Premium Polo
                - link [ref=e601] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e602]
                  - text: T-Shirts
              - generic [ref=e604] [cursor=pointer]:
                - generic [ref=e605]: 
                - text: Add to cart
            - generic [ref=e606]:
              - heading [level=2] [ref=e607]: Rs. 1500
              - paragraph [ref=e608]: Premium Polo T-Shirts
              - generic [ref=e609] [cursor=pointer]:
                - generic [ref=e610]: 
                - text: Add to cart
          - list [ref=e612]:
            - listitem [ref=e613]:
              - link [ref=e614] [cursor=pointer]:
                - /url: /product_details/30
                - generic [ref=e615]: 
                - text: View Product
        - generic [ref=e617]:
          - generic [ref=e618]:
            - generic [ref=e619]:
              - img [ref=e620]
              - heading [level=2] [ref=e621]: Rs. 850
              - paragraph [ref=e622]: Pure Cotton Neon Green Tshirt
              - generic [ref=e623] [cursor=pointer]:
                - generic [ref=e624]: 
                - text: Add to cart
            - generic [ref=e625]:
              - heading [level=2] [ref=e626]: Rs. 850
              - paragraph [ref=e627]: Pure Cotton Neon Green Tshirt
              - generic [ref=e628] [cursor=pointer]:
                - generic [ref=e629]: 
                - text: Add to cart
          - list [ref=e631]:
            - listitem [ref=e632]:
              - link [ref=e633] [cursor=pointer]:
                - /url: /product_details/31
                - generic [ref=e634]: 
                - text: View Product
        - generic [ref=e636]:
          - generic [ref=e637]:
            - generic [ref=e638]:
              - img [ref=e639]
              - heading [level=2] [ref=e640]: Rs. 799
              - paragraph [ref=e641]: Soft Stretch Jeans
              - generic [ref=e642] [cursor=pointer]:
                - generic [ref=e643]: 
                - text: Add to cart
            - generic [ref=e644]:
              - heading [level=2] [ref=e645]: Rs. 799
              - paragraph [ref=e646]: Soft Stretch Jeans
              - generic [ref=e647] [cursor=pointer]:
                - generic [ref=e648]: 
                - text: Add to cart
          - list [ref=e650]:
            - listitem [ref=e651]:
              - link [ref=e652] [cursor=pointer]:
                - /url: /product_details/33
                - generic [ref=e653]: 
                - text: View Product
        - generic [ref=e655]:
          - generic [ref=e656]:
            - generic [ref=e657]:
              - img [ref=e658]
              - heading [level=2] [ref=e659]: Rs. 1200
              - paragraph [ref=e660]: Regular Fit Straight Jeans
              - generic [ref=e661] [cursor=pointer]:
                - generic [ref=e662]: 
                - text: Add to cart
            - generic [ref=e663]:
              - heading [level=2] [ref=e664]: Rs. 1200
              - paragraph [ref=e665]: Regular Fit Straight Jeans
              - generic [ref=e666] [cursor=pointer]:
                - generic [ref=e667]: 
                - text: Add to cart
          - list [ref=e669]:
            - listitem [ref=e670]:
              - link [ref=e671] [cursor=pointer]:
                - /url: /product_details/35
                - generic [ref=e672]: 
                - text: View Product
        - generic [ref=e674]:
          - generic [ref=e675]:
            - generic [ref=e676]:
              - img [ref=e677]
              - heading [level=2] [ref=e678]: Rs. 1400
              - paragraph [ref=e679]: Grunt Blue Slim Fit Jeans
              - generic [ref=e680] [cursor=pointer]:
                - generic [ref=e681]: 
                - text: Add to cart
            - generic [ref=e682]:
              - heading [level=2] [ref=e683]: Rs. 1400
              - paragraph [ref=e684]: Grunt Blue Slim Fit Jeans
              - generic [ref=e685] [cursor=pointer]:
                - generic [ref=e686]: 
                - text: Add to cart
          - list [ref=e688]:
            - listitem [ref=e689]:
              - link [ref=e690] [cursor=pointer]:
                - /url: /product_details/37
                - generic [ref=e691]: 
                - text: View Product
        - generic [ref=e693]:
          - generic [ref=e694]:
            - generic [ref=e695]:
              - img [ref=e696]
              - heading [level=2] [ref=e697]: Rs. 2300
              - paragraph [ref=e698]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e699] [cursor=pointer]:
                - generic [ref=e700]: 
                - text: Add to cart
            - generic [ref=e701]:
              - heading [level=2] [ref=e702]: Rs. 2300
              - paragraph [ref=e703]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e704] [cursor=pointer]:
                - generic [ref=e705]: 
                - text: Add to cart
          - list [ref=e707]:
            - listitem [ref=e708]:
              - link [ref=e709] [cursor=pointer]:
                - /url: /product_details/38
                - generic [ref=e710]: 
                - text: View Product
        - generic [ref=e712]:
          - generic [ref=e713]:
            - generic [ref=e714]:
              - img [ref=e715]
              - heading [level=2] [ref=e716]: Rs. 3000
              - paragraph [ref=e717]: Cotton Silk Hand Block Print Saree
              - generic [ref=e718] [cursor=pointer]:
                - generic [ref=e719]: 
                - text: Add to cart
            - generic [ref=e720]:
              - heading [level=2] [ref=e721]: Rs. 3000
              - paragraph [ref=e722]: Cotton Silk Hand Block Print Saree
              - generic [ref=e723] [cursor=pointer]:
                - generic [ref=e724]: 
                - text: Add to cart
          - list [ref=e726]:
            - listitem [ref=e727]:
              - link [ref=e728] [cursor=pointer]:
                - /url: /product_details/39
                - generic [ref=e729]: 
                - text: View Product
        - generic [ref=e731]:
          - generic [ref=e732]:
            - generic [ref=e733]:
              - img [ref=e734]
              - heading [level=2] [ref=e735]: Rs. 3500
              - paragraph [ref=e736]: Rust Red Linen Saree
              - generic [ref=e737] [cursor=pointer]:
                - generic [ref=e738]: 
                - text: Add to cart
            - generic [ref=e739]:
              - heading [level=2] [ref=e740]: Rs. 3500
              - paragraph [ref=e741]: Rust Red Linen Saree
              - generic [ref=e742] [cursor=pointer]:
                - generic [ref=e743]: 
                - text: Add to cart
          - list [ref=e745]:
            - listitem [ref=e746]:
              - link [ref=e747] [cursor=pointer]:
                - /url: /product_details/40
                - generic [ref=e748]: 
                - text: View Product
        - generic [ref=e750]:
          - generic [ref=e751]:
            - generic [ref=e752]:
              - img [ref=e753]
              - heading [level=2] [ref=e754]: Rs. 5000
              - paragraph [ref=e755]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e756] [cursor=pointer]:
                - generic [ref=e757]: 
                - text: Add to cart
            - generic [ref=e758]:
              - heading [level=2] [ref=e759]: Rs. 5000
              - paragraph [ref=e760]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e761] [cursor=pointer]:
                - generic [ref=e762]: 
                - text: Add to cart
          - list [ref=e764]:
            - listitem [ref=e765]:
              - link [ref=e766] [cursor=pointer]:
                - /url: /product_details/41
                - generic [ref=e767]: 
                - text: View Product
        - generic [ref=e769]:
          - generic [ref=e770]:
            - generic [ref=e771]:
              - img [ref=e772]
              - heading [level=2] [ref=e773]: Rs. 1400
              - paragraph [ref=e774]: Lace Top For Women
              - generic [ref=e775] [cursor=pointer]:
                - generic [ref=e776]: 
                - text: Add to cart
            - generic [ref=e777]:
              - heading [level=2] [ref=e778]: Rs. 1400
              - paragraph [ref=e779]: Lace Top For Women
              - generic [ref=e780] [cursor=pointer]:
                - generic [ref=e781]: 
                - text: Add to cart
          - list [ref=e783]:
            - listitem [ref=e784]:
              - link [ref=e785] [cursor=pointer]:
                - /url: /product_details/42
                - generic [ref=e786]: 
                - text: View Product
        - generic [ref=e788]:
          - generic [ref=e789]:
            - generic [ref=e790]:
              - img [ref=e791]
              - heading [level=2] [ref=e792]: Rs. 1389
              - paragraph [ref=e793]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e794] [cursor=pointer]:
                - generic [ref=e795]: 
                - text: Add to cart
            - generic [ref=e796]:
              - heading [level=2] [ref=e797]: Rs. 1389
              - paragraph [ref=e798]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e799] [cursor=pointer]:
                - generic [ref=e800]: 
                - text: Add to cart
          - list [ref=e802]:
            - listitem [ref=e803]:
              - link [ref=e804] [cursor=pointer]:
                - /url: /product_details/43
                - generic [ref=e805]: 
                - text: View Product
      - generic [ref=e806]:
        - heading [level=2] [ref=e807]: recommended items
        - generic [ref=e808]:
          - generic [ref=e809]:
            - generic [ref=e813]:
              - img [ref=e814]
              - heading [level=2] [ref=e815]: Rs. 500
              - paragraph [ref=e816]: Blue Top
              - generic [ref=e817] [cursor=pointer]:
                - generic [ref=e818]: 
                - text: Add to cart
            - generic [ref=e822]:
              - img [ref=e823]
              - heading [level=2] [ref=e824]: Rs. 400
              - paragraph [ref=e825]: Men Tshirt
              - generic [ref=e826] [cursor=pointer]:
                - generic [ref=e827]: 
                - text: Add to cart
            - generic [ref=e831]:
              - img [ref=e832]
              - heading [level=2] [ref=e833]: Rs. 1000
              - paragraph [ref=e834]: Rs. 1000
              - generic [ref=e835] [cursor=pointer]:
                - generic [ref=e836]: 
                - text: Add to cart
            - text:   
          - link [ref=e837] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e838]: 
          - link [ref=e839] [cursor=pointer]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e840]: 
  - insertion [ref=e842]
  - contentinfo [ref=e844]:
    - generic [ref=e849]:
      - heading [level=2] [ref=e850]: Subscription
      - generic [ref=e851]:
        - textbox [ref=e852]:
          - /placeholder: Your email address
        - button [ref=e853] [cursor=pointer]:
          - generic [ref=e854]: 
        - paragraph [ref=e855]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e859]: Copyright © 2021 All rights reserved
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
> 9  |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
  92 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
  93 |     await products.addquantityInput.fill('2');
  94 |     await products.viewProductAddToCart.click();
  95 | 
  96 | })
```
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
          - link [ref=e17]:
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
  - generic [ref=e62]:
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
        - generic [ref=e86]:
          - heading [level=2] [ref=e87]: Brands
          - list [ref=e89]:
            - listitem [ref=e90]:
              - link [ref=e91]:
                - /url: /brand_products/Polo
                - generic [ref=e92]: (6)
                - text: Polo
            - listitem [ref=e93]:
              - link [ref=e94]:
                - /url: /brand_products/H&M
                - generic [ref=e95]: (5)
                - text: H&M
            - listitem [ref=e96]:
              - link [ref=e97]:
                - /url: /brand_products/Madame
                - generic [ref=e98]: (5)
                - text: Madame
            - listitem [ref=e99]:
              - link [ref=e100]:
                - /url: /brand_products/Mast & Harbour
                - generic [ref=e101]: (3)
                - text: Mast & Harbour
            - listitem [ref=e102]:
              - link [ref=e103]:
                - /url: /brand_products/Babyhug
                - generic [ref=e104]: (4)
                - text: Babyhug
            - listitem [ref=e105]:
              - link [ref=e106]:
                - /url: /brand_products/Allen Solly Junior
                - generic [ref=e107]: (3)
                - text: Allen Solly Junior
            - listitem [ref=e108]:
              - link [ref=e109]:
                - /url: /brand_products/Kookie Kids
                - generic [ref=e110]: (3)
                - text: Kookie Kids
            - listitem [ref=e111]:
              - link [ref=e112]:
                - /url: /brand_products/Biba
                - generic [ref=e113]: (5)
                - text: Biba
      - generic [ref=e114]:
        - generic [ref=e115]:
          - heading [level=2] [ref=e116]: Features Items
          - generic [ref=e118]:
            - generic [ref=e119]:
              - generic [ref=e120]:
                - img [ref=e121]
                - heading [level=2] [ref=e122]: Rs. 500
                - paragraph [ref=e123]: Blue Top
                - generic [ref=e124] [cursor=pointer]:
                  - generic [ref=e125]: 
                  - text: Add to cart
              - generic [ref=e126]:
                - heading [level=2] [ref=e127]: Rs. 500
                - paragraph [ref=e128]: Blue Top
                - generic [ref=e129] [cursor=pointer]:
                  - generic [ref=e130]: 
                  - text: Add to cart
            - list [ref=e132]:
              - listitem [ref=e133]:
                - link [ref=e134]:
                  - /url: /product_details/1
                  - generic [ref=e135]: 
                  - text: View Product
          - generic [ref=e137]:
            - generic [ref=e138]:
              - generic [ref=e139]:
                - img [ref=e140]
                - heading [level=2] [ref=e141]: Rs. 400
                - paragraph [ref=e142]:
                  - text: Men
                  - link [ref=e143] [cursor=pointer]:
                    - /url: "#"
                    - img [ref=e144]
                    - text: Tshirt
                  - link [ref=e146] [cursor=pointer]:
                    - img [ref=e148]
                    - text: T-Shirts
                - generic [ref=e150] [cursor=pointer]:
                  - generic [ref=e151]: 
                  - text: Add to cart
              - generic [ref=e152]:
                - heading [level=2] [ref=e153]: Rs. 400
                - paragraph [ref=e154]: Men Tshirt
                - generic [ref=e155] [cursor=pointer]:
                  - generic [ref=e156]: 
                  - text: Add to cart
            - list [ref=e158]:
              - listitem [ref=e159]:
                - link [ref=e160]:
                  - /url: /product_details/2
                  - generic [ref=e161]: 
                  - text: View Product
          - generic [ref=e163]:
            - generic [ref=e164]:
              - generic [ref=e165]:
                - img [ref=e166]
                - heading [level=2] [ref=e167]: Rs. 1000
                - paragraph [ref=e168]:
                  - link [ref=e169] [cursor=pointer]:
                    - /url: "#"
                    - img [ref=e170]
                    - text: Sleeveless Dress
                - generic [ref=e172] [cursor=pointer]:
                  - generic [ref=e173]: 
                  - text: Add to cart
              - generic [ref=e174]:
                - heading [level=2] [ref=e175]: Rs. 1000
                - paragraph [ref=e176]: Sleeveless Dress
                - generic [ref=e177] [cursor=pointer]:
                  - generic [ref=e178]: 
                  - text: Add to cart
            - list [ref=e180]:
              - listitem [ref=e181]:
                - link [ref=e182]:
                  - /url: /product_details/3
                  - generic [ref=e183]: 
                  - text: View Product
          - generic [ref=e185]:
            - generic [ref=e186]:
              - generic [ref=e187]:
                - img [ref=e188]
                - heading [level=2] [ref=e189]: Rs. 1500
                - paragraph [ref=e190]:
                  - link [ref=e191] [cursor=pointer]:
                    - /url: "#"
                    - img [ref=e192]
                    - text: Stylish Dress
                - generic [ref=e194] [cursor=pointer]:
                  - generic [ref=e195]: 
                  - text: Add to cart
              - generic [ref=e196]:
                - heading [level=2] [ref=e197]: Rs. 1500
                - paragraph [ref=e198]: Stylish Dress
                - generic [ref=e199] [cursor=pointer]:
                  - generic [ref=e200]: 
                  - text: Add to cart
            - list [ref=e202]:
              - listitem [ref=e203]:
                - link [ref=e204]:
                  - /url: /product_details/4
                  - generic [ref=e205]: 
                  - text: View Product
          - generic [ref=e207]:
            - generic [ref=e208]:
              - generic [ref=e209]:
                - img [ref=e210]
                - heading [level=2] [ref=e211]: Rs. 600
                - paragraph [ref=e212]: Winter Top
                - generic [ref=e213] [cursor=pointer]:
                  - generic [ref=e214]: 
                  - text: Add to cart
              - generic [ref=e215]:
                - heading [level=2] [ref=e216]: Rs. 600
                - paragraph [ref=e217]: Winter Top
                - generic [ref=e218] [cursor=pointer]:
                  - generic [ref=e219]: 
                  - text: Add to cart
            - list [ref=e221]:
              - listitem [ref=e222]:
                - link [ref=e223]:
                  - /url: /product_details/5
                  - generic [ref=e224]: 
                  - text: View Product
          - generic [ref=e226]:
            - generic [ref=e227]:
              - generic [ref=e228]:
                - img [ref=e229]
                - heading [level=2] [ref=e230]: Rs. 400
                - paragraph [ref=e231]: Summer White Top
                - generic [ref=e232] [cursor=pointer]:
                  - generic [ref=e233]: 
                  - text: Add to cart
              - generic [ref=e234]:
                - heading [level=2] [ref=e235]: Rs. 400
                - paragraph [ref=e236]: Summer White Top
                - generic [ref=e237] [cursor=pointer]:
                  - generic [ref=e238]: 
                  - text: Add to cart
            - list [ref=e240]:
              - listitem [ref=e241]:
                - link [ref=e242]:
                  - /url: /product_details/6
                  - generic [ref=e243]: 
                  - text: View Product
          - generic [ref=e245]:
            - generic [ref=e246]:
              - generic [ref=e247]:
                - img [ref=e248]
                - heading [level=2] [ref=e249]: Rs. 1000
                - paragraph [ref=e250]: Madame Top For Women
                - generic [ref=e251] [cursor=pointer]:
                  - generic [ref=e252]: 
                  - text: Add to cart
              - generic [ref=e253]:
                - heading [level=2] [ref=e254]: Rs. 1000
                - paragraph [ref=e255]: Madame Top For Women
                - generic [ref=e256] [cursor=pointer]:
                  - generic [ref=e257]: 
                  - text: Add to cart
            - list [ref=e259]:
              - listitem [ref=e260]:
                - link [ref=e261]:
                  - /url: /product_details/7
                  - generic [ref=e262]: 
                  - text: View Product
          - generic [ref=e264]:
            - generic [ref=e265]:
              - generic [ref=e266]:
                - img [ref=e267]
                - heading [level=2] [ref=e268]: Rs. 700
                - paragraph [ref=e269]: Fancy Green Top
                - generic [ref=e270] [cursor=pointer]:
                  - generic [ref=e271]: 
                  - text: Add to cart
              - generic [ref=e272]:
                - heading [level=2] [ref=e273]: Rs. 700
                - paragraph [ref=e274]: Fancy Green Top
                - generic [ref=e275] [cursor=pointer]:
                  - generic [ref=e276]: 
                  - text: Add to cart
            - list [ref=e278]:
              - listitem [ref=e279]:
                - link [ref=e280]:
                  - /url: /product_details/8
                  - generic [ref=e281]: 
                  - text: View Product
          - generic [ref=e283]:
            - generic [ref=e284]:
              - generic [ref=e285]:
                - img [ref=e286]
                - heading [level=2] [ref=e287]: Rs. 499
                - paragraph [ref=e288]: Sleeves Printed Top - White
                - generic [ref=e289] [cursor=pointer]:
                  - generic [ref=e290]: 
                  - text: Add to cart
              - generic [ref=e291]:
                - heading [level=2] [ref=e292]: Rs. 499
                - paragraph [ref=e293]: Sleeves Printed Top - White
                - generic [ref=e294] [cursor=pointer]:
                  - generic [ref=e295]: 
                  - text: Add to cart
            - list [ref=e297]:
              - listitem [ref=e298]:
                - link [ref=e299]:
                  - /url: /product_details/11
                  - generic [ref=e300]: 
                  - text: View Product
          - generic [ref=e302]:
            - generic [ref=e303]:
              - generic [ref=e304]:
                - img [ref=e305]
                - heading [level=2] [ref=e306]: Rs. 359
                - paragraph [ref=e307]: Half Sleeves Top Schiffli Detailing - Pink
                - generic [ref=e308] [cursor=pointer]:
                  - generic [ref=e309]: 
                  - text: Add to cart
              - generic [ref=e310]:
                - heading [level=2] [ref=e311]: Rs. 359
                - paragraph [ref=e312]: Half Sleeves Top Schiffli Detailing - Pink
                - generic [ref=e313] [cursor=pointer]:
                  - generic [ref=e314]: 
                  - text: Add to cart
            - list [ref=e316]:
              - listitem [ref=e317]:
                - link [ref=e318]:
                  - /url: /product_details/12
                  - generic [ref=e319]: 
                  - text: View Product
          - generic [ref=e321]:
            - generic [ref=e322]:
              - generic [ref=e323]:
                - img [ref=e324]
                - heading [level=2] [ref=e325]: Rs. 278
                - paragraph [ref=e326]: Frozen Tops For Kids
                - generic [ref=e327] [cursor=pointer]:
                  - generic [ref=e328]: 
                  - text: Add to cart
              - generic [ref=e329]:
                - heading [level=2] [ref=e330]: Rs. 278
                - paragraph [ref=e331]: Frozen Tops For Kids
                - generic [ref=e332] [cursor=pointer]:
                  - generic [ref=e333]: 
                  - text: Add to cart
            - list [ref=e335]:
              - listitem [ref=e336]:
                - link [ref=e337]:
                  - /url: /product_details/13
                  - generic [ref=e338]: 
                  - text: View Product
          - generic [ref=e340]:
            - generic [ref=e341]:
              - generic [ref=e342]:
                - img [ref=e343]
                - heading [level=2] [ref=e344]: Rs. 679
                - paragraph [ref=e345]: Full Sleeves Top Cherry - Pink
                - generic [ref=e346] [cursor=pointer]:
                  - generic [ref=e347]: 
                  - text: Add to cart
              - generic [ref=e348]:
                - heading [level=2] [ref=e349]: Rs. 679
                - paragraph [ref=e350]: Full Sleeves Top Cherry - Pink
                - generic [ref=e351] [cursor=pointer]:
                  - generic [ref=e352]: 
                  - text: Add to cart
            - list [ref=e354]:
              - listitem [ref=e355]:
                - link [ref=e356]:
                  - /url: /product_details/14
                  - generic [ref=e357]: 
                  - text: View Product
          - generic [ref=e359]:
            - generic [ref=e360]:
              - generic [ref=e361]:
                - img [ref=e362]
                - heading [level=2] [ref=e363]: Rs. 315
                - paragraph [ref=e364]: Printed Off Shoulder Top - White
                - generic [ref=e365] [cursor=pointer]:
                  - generic [ref=e366]: 
                  - text: Add to cart
              - generic [ref=e367]:
                - heading [level=2] [ref=e368]: Rs. 315
                - paragraph [ref=e369]: Printed Off Shoulder Top - White
                - generic [ref=e370] [cursor=pointer]:
                  - generic [ref=e371]: 
                  - text: Add to cart
            - list [ref=e373]:
              - listitem [ref=e374]:
                - link [ref=e375]:
                  - /url: /product_details/15
                  - generic [ref=e376]: 
                  - text: View Product
          - generic [ref=e378]:
            - generic [ref=e379]:
              - generic [ref=e380]:
                - img [ref=e381]
                - heading [level=2] [ref=e382]: Rs. 478
                - paragraph [ref=e383]: Sleeves Top and Short - Blue & Pink
                - generic [ref=e384] [cursor=pointer]:
                  - generic [ref=e385]: 
                  - text: Add to cart
              - generic [ref=e386]:
                - heading [level=2] [ref=e387]: Rs. 478
                - paragraph [ref=e388]: Sleeves Top and Short - Blue & Pink
                - generic [ref=e389] [cursor=pointer]:
                  - generic [ref=e390]: 
                  - text: Add to cart
            - list [ref=e392]:
              - listitem [ref=e393]:
                - link [ref=e394]:
                  - /url: /product_details/16
                  - generic [ref=e395]: 
                  - text: View Product
          - generic [ref=e397]:
            - generic [ref=e398]:
              - generic [ref=e399]:
                - img [ref=e400]
                - heading [level=2] [ref=e401]: Rs. 1200
                - paragraph [ref=e402]: Little Girls Mr. Panda Shirt
                - generic [ref=e403] [cursor=pointer]:
                  - generic [ref=e404]: 
                  - text: Add to cart
              - generic [ref=e405]:
                - heading [level=2] [ref=e406]: Rs. 1200
                - paragraph [ref=e407]: Little Girls Mr. Panda Shirt
                - generic [ref=e408] [cursor=pointer]:
                  - generic [ref=e409]: 
                  - text: Add to cart
            - list [ref=e411]:
              - listitem [ref=e412]:
                - link [ref=e413]:
                  - /url: /product_details/18
                  - generic [ref=e414]: 
                  - text: View Product
          - generic [ref=e416]:
            - generic [ref=e417]:
              - generic [ref=e418]:
                - img [ref=e419]
                - heading [level=2] [ref=e420]: Rs. 1050
                - paragraph [ref=e421]: Sleeveless Unicorn Patch Gown - Pink
                - generic [ref=e422] [cursor=pointer]:
                  - generic [ref=e423]: 
                  - text: Add to cart
              - generic [ref=e424]:
                - heading [level=2] [ref=e425]: Rs. 1050
                - paragraph [ref=e426]: Sleeveless Unicorn Patch Gown - Pink
                - generic [ref=e427] [cursor=pointer]:
                  - generic [ref=e428]: 
                  - text: Add to cart
            - list [ref=e430]:
              - listitem [ref=e431]:
                - link [ref=e432]:
                  - /url: /product_details/19
                  - generic [ref=e433]: 
                  - text: View Product
          - generic [ref=e435]:
            - generic [ref=e436]:
              - generic [ref=e437]:
                - img [ref=e438]
                - heading [level=2] [ref=e439]: Rs. 1190
                - paragraph [ref=e440]: Cotton Mull Embroidered Dress
                - generic [ref=e441] [cursor=pointer]:
                  - generic [ref=e442]: 
                  - text: Add to cart
              - generic [ref=e443]:
                - heading [level=2] [ref=e444]: Rs. 1190
                - paragraph [ref=e445]: Cotton Mull Embroidered Dress
                - generic [ref=e446] [cursor=pointer]:
                  - generic [ref=e447]: 
                  - text: Add to cart
            - list [ref=e449]:
              - listitem [ref=e450]:
                - link [ref=e451]:
                  - /url: /product_details/20
                  - generic [ref=e452]: 
                  - text: View Product
          - generic [ref=e454]:
            - generic [ref=e455]:
              - generic [ref=e456]:
                - img [ref=e457]
                - heading [level=2] [ref=e458]: Rs. 1530
                - paragraph [ref=e459]: Blue Cotton Indie Mickey Dress
                - generic [ref=e460] [cursor=pointer]:
                  - generic [ref=e461]: 
                  - text: Add to cart
              - generic [ref=e462]:
                - heading [level=2] [ref=e463]: Rs. 1530
                - paragraph [ref=e464]: Blue Cotton Indie Mickey Dress
                - generic [ref=e465] [cursor=pointer]:
                  - generic [ref=e466]: 
                  - text: Add to cart
            - list [ref=e468]:
              - listitem [ref=e469]:
                - link [ref=e470]:
                  - /url: /product_details/21
                  - generic [ref=e471]: 
                  - text: View Product
          - generic [ref=e473]:
            - generic [ref=e474]:
              - generic [ref=e475]:
                - img [ref=e476]
                - heading [level=2] [ref=e477]: Rs. 1600
                - paragraph [ref=e478]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
                - generic [ref=e479] [cursor=pointer]:
                  - generic [ref=e480]: 
                  - text: Add to cart
              - generic [ref=e481]:
                - heading [level=2] [ref=e482]: Rs. 1600
                - paragraph [ref=e483]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
                - generic [ref=e484] [cursor=pointer]:
                  - generic [ref=e485]: 
                  - text: Add to cart
            - list [ref=e487]:
              - listitem [ref=e488]:
                - link [ref=e489]:
                  - /url: /product_details/22
                  - generic [ref=e490]: 
                  - text: View Product
          - generic [ref=e492]:
            - generic [ref=e493]:
              - generic [ref=e494]:
                - img [ref=e495]
                - heading [level=2] [ref=e496]: Rs. 1100
                - paragraph [ref=e497]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
                - generic [ref=e498] [cursor=pointer]:
                  - generic [ref=e499]: 
                  - text: Add to cart
              - generic [ref=e500]:
                - heading [level=2] [ref=e501]: Rs. 1100
                - paragraph [ref=e502]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
                - generic [ref=e503] [cursor=pointer]:
                  - generic [ref=e504]: 
                  - text: Add to cart
            - list [ref=e506]:
              - listitem [ref=e507]:
                - link [ref=e508]:
                  - /url: /product_details/23
                  - generic [ref=e509]: 
                  - text: View Product
          - generic [ref=e511]:
            - generic [ref=e512]:
              - generic [ref=e513]:
                - img [ref=e514]
                - heading [level=2] [ref=e515]: Rs. 849
                - paragraph [ref=e516]: Colour Blocked Shirt – Sky Blue
                - generic [ref=e517] [cursor=pointer]:
                  - generic [ref=e518]: 
                  - text: Add to cart
              - generic [ref=e519]:
                - heading [level=2] [ref=e520]: Rs. 849
                - paragraph [ref=e521]: Colour Blocked Shirt – Sky Blue
                - generic [ref=e522] [cursor=pointer]:
                  - generic [ref=e523]: 
                  - text: Add to cart
            - list [ref=e525]:
              - listitem [ref=e526]:
                - link [ref=e527]:
                  - /url: /product_details/24
                  - generic [ref=e528]: 
                  - text: View Product
          - generic [ref=e530]:
            - generic [ref=e531]:
              - generic [ref=e532]:
                - img [ref=e533]
                - heading [level=2] [ref=e534]: Rs. 1299
                - paragraph [ref=e535]: Pure Cotton V-Neck T-Shirt
                - generic [ref=e536] [cursor=pointer]:
                  - generic [ref=e537]: 
                  - text: Add to cart
              - generic [ref=e538]:
                - heading [level=2] [ref=e539]: Rs. 1299
                - paragraph [ref=e540]: Pure Cotton V-Neck T-Shirt
                - generic [ref=e541] [cursor=pointer]:
                  - generic [ref=e542]: 
                  - text: Add to cart
            - list [ref=e544]:
              - listitem [ref=e545]:
                - link [ref=e546]:
                  - /url: /product_details/28
                  - generic [ref=e547]: 
                  - text: View Product
          - generic [ref=e549]:
            - generic [ref=e550]:
              - generic [ref=e551]:
                - img [ref=e552]
                - heading [level=2] [ref=e553]: Rs. 1000
                - paragraph [ref=e554]: Green Side Placket Detail T-Shirt
                - generic [ref=e555] [cursor=pointer]:
                  - generic [ref=e556]: 
                  - text: Add to cart
              - generic [ref=e557]:
                - heading [level=2] [ref=e558]: Rs. 1000
                - paragraph [ref=e559]: Green Side Placket Detail T-Shirt
                - generic [ref=e560] [cursor=pointer]:
                  - generic [ref=e561]: 
                  - text: Add to cart
            - list [ref=e563]:
              - listitem [ref=e564]:
                - link [ref=e565]:
                  - /url: /product_details/29
                  - generic [ref=e566]: 
                  - text: View Product
          - generic [ref=e568]:
            - generic [ref=e569]:
              - generic [ref=e570]:
                - img [ref=e571]
                - heading [level=2] [ref=e572]: Rs. 1500
                - paragraph [ref=e573]: Premium Polo T-Shirts
                - generic [ref=e574] [cursor=pointer]:
                  - generic [ref=e575]: 
                  - text: Add to cart
              - generic [ref=e576]:
                - heading [level=2] [ref=e577]: Rs. 1500
                - paragraph [ref=e578]: Premium Polo T-Shirts
                - generic [ref=e579] [cursor=pointer]:
                  - generic [ref=e580]: 
                  - text: Add to cart
            - list [ref=e582]:
              - listitem [ref=e583]:
                - link [ref=e584]:
                  - /url: /product_details/30
                  - generic [ref=e585]: 
                  - text: View Product
          - generic [ref=e587]:
            - generic [ref=e588]:
              - generic [ref=e589]:
                - img [ref=e590]
                - heading [level=2] [ref=e591]: Rs. 850
                - paragraph [ref=e592]: Pure Cotton Neon Green Tshirt
                - generic [ref=e593] [cursor=pointer]:
                  - generic [ref=e594]: 
                  - text: Add to cart
              - generic [ref=e595]:
                - heading [level=2] [ref=e596]: Rs. 850
                - paragraph [ref=e597]: Pure Cotton Neon Green Tshirt
                - generic [ref=e598] [cursor=pointer]:
                  - generic [ref=e599]: 
                  - text: Add to cart
            - list [ref=e601]:
              - listitem [ref=e602]:
                - link [ref=e603]:
                  - /url: /product_details/31
                  - generic [ref=e604]: 
                  - text: View Product
          - generic [ref=e606]:
            - generic [ref=e607]:
              - generic [ref=e608]:
                - img [ref=e609]
                - heading [level=2] [ref=e610]: Rs. 799
                - paragraph [ref=e611]: Soft Stretch Jeans
                - generic [ref=e612] [cursor=pointer]:
                  - generic [ref=e613]: 
                  - text: Add to cart
              - generic [ref=e614]:
                - heading [level=2] [ref=e615]: Rs. 799
                - paragraph [ref=e616]: Soft Stretch Jeans
                - generic [ref=e617] [cursor=pointer]:
                  - generic [ref=e618]: 
                  - text: Add to cart
            - list [ref=e620]:
              - listitem [ref=e621]:
                - link [ref=e622]:
                  - /url: /product_details/33
                  - generic [ref=e623]: 
                  - text: View Product
          - generic [ref=e625]:
            - generic [ref=e626]:
              - generic [ref=e627]:
                - img [ref=e628]
                - heading [level=2] [ref=e629]: Rs. 1200
                - paragraph [ref=e630]: Regular Fit Straight Jeans
                - generic [ref=e631] [cursor=pointer]:
                  - generic [ref=e632]: 
                  - text: Add to cart
              - generic [ref=e633]:
                - heading [level=2] [ref=e634]: Rs. 1200
                - paragraph [ref=e635]: Regular Fit Straight Jeans
                - generic [ref=e636] [cursor=pointer]:
                  - generic [ref=e637]: 
                  - text: Add to cart
            - list [ref=e639]:
              - listitem [ref=e640]:
                - link [ref=e641]:
                  - /url: /product_details/35
                  - generic [ref=e642]: 
                  - text: View Product
          - generic [ref=e644]:
            - generic [ref=e645]:
              - generic [ref=e646]:
                - img [ref=e647]
                - heading [level=2] [ref=e648]: Rs. 1400
                - paragraph [ref=e649]: Grunt Blue Slim Fit Jeans
                - generic [ref=e650] [cursor=pointer]:
                  - generic [ref=e651]: 
                  - text: Add to cart
              - generic [ref=e652]:
                - heading [level=2] [ref=e653]: Rs. 1400
                - paragraph [ref=e654]: Grunt Blue Slim Fit Jeans
                - generic [ref=e655] [cursor=pointer]:
                  - generic [ref=e656]: 
                  - text: Add to cart
            - list [ref=e658]:
              - listitem [ref=e659]:
                - link [ref=e660]:
                  - /url: /product_details/37
                  - generic [ref=e661]: 
                  - text: View Product
          - generic [ref=e663]:
            - generic [ref=e664]:
              - generic [ref=e665]:
                - img [ref=e666]
                - heading [level=2] [ref=e667]: Rs. 2300
                - paragraph [ref=e668]: Rose Pink Embroidered Maxi Dress
                - generic [ref=e669] [cursor=pointer]:
                  - generic [ref=e670]: 
                  - text: Add to cart
              - generic [ref=e671]:
                - heading [level=2] [ref=e672]: Rs. 2300
                - paragraph [ref=e673]: Rose Pink Embroidered Maxi Dress
                - generic [ref=e674] [cursor=pointer]:
                  - generic [ref=e675]: 
                  - text: Add to cart
            - list [ref=e677]:
              - listitem [ref=e678]:
                - link [ref=e679]:
                  - /url: /product_details/38
                  - generic [ref=e680]: 
                  - text: View Product
          - generic [ref=e682]:
            - generic [ref=e683]:
              - generic [ref=e684]:
                - img [ref=e685]
                - heading [level=2] [ref=e686]: Rs. 3000
                - paragraph [ref=e687]: Cotton Silk Hand Block Print Saree
                - generic [ref=e688] [cursor=pointer]:
                  - generic [ref=e689]: 
                  - text: Add to cart
              - generic [ref=e690]:
                - heading [level=2] [ref=e691]: Rs. 3000
                - paragraph [ref=e692]: Cotton Silk Hand Block Print Saree
                - generic [ref=e693] [cursor=pointer]:
                  - generic [ref=e694]: 
                  - text: Add to cart
            - list [ref=e696]:
              - listitem [ref=e697]:
                - link [ref=e698]:
                  - /url: /product_details/39
                  - generic [ref=e699]: 
                  - text: View Product
          - generic [ref=e701]:
            - generic [ref=e702]:
              - generic [ref=e703]:
                - img [ref=e704]
                - heading [level=2] [ref=e705]: Rs. 3500
                - paragraph [ref=e706]: Rust Red Linen Saree
                - generic [ref=e707] [cursor=pointer]:
                  - generic [ref=e708]: 
                  - text: Add to cart
              - generic [ref=e709]:
                - heading [level=2] [ref=e710]: Rs. 3500
                - paragraph [ref=e711]: Rust Red Linen Saree
                - generic [ref=e712] [cursor=pointer]:
                  - generic [ref=e713]: 
                  - text: Add to cart
            - list [ref=e715]:
              - listitem [ref=e716]:
                - link [ref=e717]:
                  - /url: /product_details/40
                  - generic [ref=e718]: 
                  - text: View Product
          - generic [ref=e720]:
            - generic [ref=e721]:
              - generic [ref=e722]:
                - img [ref=e723]
                - heading [level=2] [ref=e724]: Rs. 5000
                - paragraph [ref=e725]: Beautiful Peacock Blue Cotton Linen Saree
                - generic [ref=e726] [cursor=pointer]:
                  - generic [ref=e727]: 
                  - text: Add to cart
              - generic [ref=e728]:
                - heading [level=2] [ref=e729]: Rs. 5000
                - paragraph [ref=e730]: Beautiful Peacock Blue Cotton Linen Saree
                - generic [ref=e731] [cursor=pointer]:
                  - generic [ref=e732]: 
                  - text: Add to cart
            - list [ref=e734]:
              - listitem [ref=e735]:
                - link [ref=e736]:
                  - /url: /product_details/41
                  - generic [ref=e737]: 
                  - text: View Product
          - generic [ref=e739]:
            - generic [ref=e740]:
              - generic [ref=e741]:
                - img [ref=e742]
                - heading [level=2] [ref=e743]: Rs. 1400
                - paragraph [ref=e744]: Lace Top For Women
                - generic [ref=e745] [cursor=pointer]:
                  - generic [ref=e746]: 
                  - text: Add to cart
              - generic [ref=e747]:
                - heading [level=2] [ref=e748]: Rs. 1400
                - paragraph [ref=e749]: Lace Top For Women
                - generic [ref=e750] [cursor=pointer]:
                  - generic [ref=e751]: 
                  - text: Add to cart
            - list [ref=e753]:
              - listitem [ref=e754]:
                - link [ref=e755]:
                  - /url: /product_details/42
                  - generic [ref=e756]: 
                  - text: View Product
          - generic [ref=e758]:
            - generic [ref=e759]:
              - generic [ref=e760]:
                - img [ref=e761]
                - heading [level=2] [ref=e762]: Rs. 1389
                - paragraph [ref=e763]: GRAPHIC DESIGN MEN T SHIRT - BLUE
                - generic [ref=e764] [cursor=pointer]:
                  - generic [ref=e765]: 
                  - text: Add to cart
              - generic [ref=e766]:
                - heading [level=2] [ref=e767]: Rs. 1389
                - paragraph [ref=e768]: GRAPHIC DESIGN MEN T SHIRT - BLUE
                - generic [ref=e769] [cursor=pointer]:
                  - generic [ref=e770]: 
                  - text: Add to cart
            - list [ref=e772]:
              - listitem [ref=e773]:
                - link [ref=e774]:
                  - /url: /product_details/43
                  - generic [ref=e775]: 
                  - text: View Product
        - generic [ref=e776]:
          - heading [level=2] [ref=e777]: recommended items
          - generic [ref=e778]:
            - generic [ref=e779]:
              - generic [ref=e783]:
                - img [ref=e784]
                - heading [level=2] [ref=e785]: Rs. 500
                - paragraph [ref=e786]: Blue Top
                - generic [ref=e787] [cursor=pointer]:
                  - generic [ref=e788]: 
                  - text: Add to cart
              - generic [ref=e792]:
                - img [ref=e793]
                - heading [level=2] [ref=e794]: Rs. 400
                - paragraph [ref=e795]: Men Tshirt
                - generic [ref=e796] [cursor=pointer]:
                  - generic [ref=e797]: 
                  - text: Add to cart
              - generic [ref=e801]:
                - img [ref=e802]
                - heading [level=2] [ref=e803]: Rs. 1000
                - paragraph [ref=e804]: Rs. 1000
                - generic [ref=e805] [cursor=pointer]:
                  - generic [ref=e806]: 
                  - text: Add to cart
              - text:   
            - link [ref=e807]:
              - /url: "#recommended-item-carousel"
              - generic [ref=e808]: 
            - link [ref=e809]:
              - /url: "#recommended-item-carousel"
              - generic [ref=e810]: 
    - insertion [ref=e812]
  - contentinfo [ref=e814]:
    - generic [ref=e819]:
      - heading [level=2] [ref=e820]: Subscription
      - generic [ref=e821]:
        - textbox [ref=e822]:
          - /placeholder: Your email address
        - button [ref=e823] [cursor=pointer]:
          - generic [ref=e824]: 
        - paragraph [ref=e825]: Get the most recent updates from our site and be updated your self...
    - generic [ref=e826]:
      - insertion [ref=e828]
      - paragraph [ref=e832]: Copyright © 2021 All rights reserved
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
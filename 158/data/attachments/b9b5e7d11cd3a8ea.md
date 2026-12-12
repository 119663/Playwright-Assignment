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
  - generic [ref=e38]:
    - img [ref=e39]
    - textbox [ref=e40]:
      - /placeholder: Search Product
    - button [ref=e41] [cursor=pointer]:
      - generic [ref=e42]: 
  - generic [ref=e45]:
    - generic [ref=e47]:
      - heading [level=2] [ref=e48]: Category
      - generic [ref=e49]:
        - heading [level=4] [ref=e52]:
          - link [ref=e53]:
            - /url: "#Women"
            - generic [ref=e55]: 
            - text: Women
        - heading [level=4] [ref=e58]:
          - link [ref=e59]:
            - /url: "#Men"
            - generic [ref=e61]: 
            - text: Men
        - heading [level=4] [ref=e64]:
          - link [ref=e65]:
            - /url: "#Kids"
            - generic [ref=e67]: 
            - text: Kids
      - insertion [ref=e69]:
        - generic [ref=e72]:
          - heading [level=2] [ref=e74]: Discover more
          - link [ref=e75] [cursor=pointer]:
            - generic [ref=e76]: Product Catalog
            - img [ref=e78]
          - link [ref=e80] [cursor=pointer]:
            - generic [ref=e81]: Frozen Tops For Kids
            - img [ref=e83]
          - link [ref=e85] [cursor=pointer]:
            - generic [ref=e86]: Cotton Mull Embroidered Dress
            - img [ref=e88]
          - link [ref=e90] [cursor=pointer]:
            - generic [ref=e91]: Automation practice website
            - img [ref=e93]
          - link [ref=e95] [cursor=pointer]:
            - generic [ref=e96]: Pure Cotton V-Neck T-Shirt
            - img [ref=e98]
          - link [ref=e100] [cursor=pointer]:
            - generic [ref=e101]: Kids' Dresses
            - img [ref=e103]
          - link [ref=e105] [cursor=pointer]:
            - generic [ref=e106]: Software Testing tutorials
            - img [ref=e108]
          - link [ref=e110] [cursor=pointer]:
            - generic [ref=e111]: Premium Polo T-Shirts
            - img [ref=e113]
      - generic [ref=e115]:
        - heading [level=2] [ref=e116]: Brands
        - list [ref=e118]:
          - listitem [ref=e119]:
            - link [ref=e120]:
              - /url: /brand_products/Polo
              - generic [ref=e121]: (6)
              - text: Polo
          - listitem [ref=e122]:
            - link [ref=e123]:
              - /url: /brand_products/H&M
              - generic [ref=e124]: (5)
              - text: H&M
          - listitem [ref=e125]:
            - link [ref=e126]:
              - /url: /brand_products/Madame
              - generic [ref=e127]: (5)
              - text: Madame
          - listitem [ref=e128]:
            - link [ref=e129]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e130]: (3)
              - text: Mast & Harbour
          - listitem [ref=e131]:
            - link [ref=e132]:
              - /url: /brand_products/Babyhug
              - generic [ref=e133]: (4)
              - text: Babyhug
          - listitem [ref=e134]:
            - link [ref=e135]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e136]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e137]:
            - link [ref=e138]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e139]: (3)
              - text: Kookie Kids
          - listitem [ref=e140]:
            - link [ref=e141]:
              - /url: /brand_products/Biba
              - generic [ref=e142]: (5)
              - text: Biba
    - generic [ref=e144]:
      - heading [level=2] [ref=e145]: All Products
      - generic [ref=e147]:
        - generic [ref=e148]:
          - generic [ref=e149]:
            - img [ref=e150]
            - heading [level=2] [ref=e151]: Rs. 500
            - paragraph [ref=e152]: Blue Top
            - generic [ref=e153] [cursor=pointer]:
              - generic [ref=e154]: 
              - text: Add to cart
          - generic [ref=e155]:
            - heading [level=2] [ref=e156]: Rs. 500
            - paragraph [ref=e157]: Blue Top
            - generic [ref=e158] [cursor=pointer]:
              - generic [ref=e159]: 
              - text: Add to cart
        - list [ref=e161]:
          - listitem [ref=e162]:
            - link [active] [ref=e163]:
              - /url: /product_details/1
              - generic [ref=e164]: 
              - text: View Product
      - generic [ref=e166]:
        - generic [ref=e167]:
          - generic [ref=e168]:
            - img [ref=e169]
            - heading [level=2] [ref=e170]: Rs. 400
            - paragraph [ref=e171]:
              - text: Men
              - link [ref=e172] [cursor=pointer]:
                - /url: "#"
                - img [ref=e173]
                - text: Tshirt
              - link [ref=e175] [cursor=pointer]:
                - img [ref=e177]
                - text: Men's T-Shirts
            - generic [ref=e179] [cursor=pointer]:
              - generic [ref=e180]: 
              - text: Add to cart
          - generic [ref=e181]:
            - heading [level=2] [ref=e182]: Rs. 400
            - paragraph [ref=e183]: Men Tshirt
            - generic [ref=e184] [cursor=pointer]:
              - generic [ref=e185]: 
              - text: Add to cart
        - list [ref=e187]:
          - listitem [ref=e188]:
            - link [ref=e189]:
              - /url: /product_details/2
              - generic [ref=e190]: 
              - text: View Product
      - generic [ref=e192]:
        - generic [ref=e193]:
          - generic [ref=e194]:
            - img [ref=e195]
            - heading [level=2] [ref=e196]: Rs. 1000
            - paragraph [ref=e197]:
              - link [ref=e198] [cursor=pointer]:
                - /url: "#"
                - img [ref=e199]
                - text: Sleeveless Dress
            - generic [ref=e201] [cursor=pointer]:
              - generic [ref=e202]: 
              - text: Add to cart
          - generic [ref=e203]:
            - heading [level=2] [ref=e204]: Rs. 1000
            - paragraph [ref=e205]: Sleeveless Dress
            - generic [ref=e206] [cursor=pointer]:
              - generic [ref=e207]: 
              - text: Add to cart
        - list [ref=e209]:
          - listitem [ref=e210]:
            - link [ref=e211]:
              - /url: /product_details/3
              - generic [ref=e212]: 
              - text: View Product
      - generic [ref=e214]:
        - generic [ref=e215]:
          - generic [ref=e216]:
            - img [ref=e217]
            - heading [level=2] [ref=e218]: Rs. 1500
            - paragraph [ref=e219]:
              - text: Stylish
              - link [ref=e220] [cursor=pointer]:
                - /url: "#"
                - img [ref=e221]
                - text: Dress
            - generic [ref=e223] [cursor=pointer]:
              - generic [ref=e224]: 
              - text: Add to cart
          - generic [ref=e225]:
            - heading [level=2] [ref=e226]: Rs. 1500
            - paragraph [ref=e227]: Stylish Dress
            - generic [ref=e228] [cursor=pointer]:
              - generic [ref=e229]: 
              - text: Add to cart
        - list [ref=e231]:
          - listitem [ref=e232]:
            - link [ref=e233]:
              - /url: /product_details/4
              - generic [ref=e234]: 
              - text: View Product
      - generic [ref=e236]:
        - generic [ref=e237]:
          - generic [ref=e238]:
            - img [ref=e239]
            - heading [level=2] [ref=e240]: Rs. 600
            - paragraph [ref=e241]: Winter Top
            - generic [ref=e242] [cursor=pointer]:
              - generic [ref=e243]: 
              - text: Add to cart
          - generic [ref=e244]:
            - heading [level=2] [ref=e245]: Rs. 600
            - paragraph [ref=e246]: Winter Top
            - generic [ref=e247] [cursor=pointer]:
              - generic [ref=e248]: 
              - text: Add to cart
        - list [ref=e250]:
          - listitem [ref=e251]:
            - link [ref=e252]:
              - /url: /product_details/5
              - generic [ref=e253]: 
              - text: View Product
      - generic [ref=e255]:
        - generic [ref=e256]:
          - generic [ref=e257]:
            - img [ref=e258]
            - heading [level=2] [ref=e259]: Rs. 400
            - paragraph [ref=e260]: Summer White Top
            - generic [ref=e261] [cursor=pointer]:
              - generic [ref=e262]: 
              - text: Add to cart
          - generic [ref=e263]:
            - heading [level=2] [ref=e264]: Rs. 400
            - paragraph [ref=e265]: Summer White Top
            - generic [ref=e266] [cursor=pointer]:
              - generic [ref=e267]: 
              - text: Add to cart
        - list [ref=e269]:
          - listitem [ref=e270]:
            - link [ref=e271]:
              - /url: /product_details/6
              - generic [ref=e272]: 
              - text: View Product
      - generic [ref=e274]:
        - generic [ref=e275]:
          - generic [ref=e276]:
            - img [ref=e277]
            - heading [level=2] [ref=e278]: Rs. 1000
            - paragraph [ref=e279]: Madame Top For Women
            - generic [ref=e280] [cursor=pointer]:
              - generic [ref=e281]: 
              - text: Add to cart
          - generic [ref=e282]:
            - heading [level=2] [ref=e283]: Rs. 1000
            - paragraph [ref=e284]: Madame Top For Women
            - generic [ref=e285] [cursor=pointer]:
              - generic [ref=e286]: 
              - text: Add to cart
        - list [ref=e288]:
          - listitem [ref=e289]:
            - link [ref=e290]:
              - /url: /product_details/7
              - generic [ref=e291]: 
              - text: View Product
      - generic [ref=e293]:
        - generic [ref=e294]:
          - generic [ref=e295]:
            - img [ref=e296]
            - heading [level=2] [ref=e297]: Rs. 700
            - paragraph [ref=e298]: Fancy Green Top
            - generic [ref=e299] [cursor=pointer]:
              - generic [ref=e300]: 
              - text: Add to cart
          - generic [ref=e301]:
            - heading [level=2] [ref=e302]: Rs. 700
            - paragraph [ref=e303]: Fancy Green Top
            - generic [ref=e304] [cursor=pointer]:
              - generic [ref=e305]: 
              - text: Add to cart
        - list [ref=e307]:
          - listitem [ref=e308]:
            - link [ref=e309]:
              - /url: /product_details/8
              - generic [ref=e310]: 
              - text: View Product
      - generic [ref=e312]:
        - generic [ref=e313]:
          - generic [ref=e314]:
            - img [ref=e315]
            - heading [level=2] [ref=e316]: Rs. 499
            - paragraph [ref=e317]: Sleeves Printed Top - White
            - generic [ref=e318] [cursor=pointer]:
              - generic [ref=e319]: 
              - text: Add to cart
          - generic [ref=e320]:
            - heading [level=2] [ref=e321]: Rs. 499
            - paragraph [ref=e322]: Sleeves Printed Top - White
            - generic [ref=e323] [cursor=pointer]:
              - generic [ref=e324]: 
              - text: Add to cart
        - list [ref=e326]:
          - listitem [ref=e327]:
            - link [ref=e328]:
              - /url: /product_details/11
              - generic [ref=e329]: 
              - text: View Product
      - generic [ref=e331]:
        - generic [ref=e332]:
          - generic [ref=e333]:
            - img [ref=e334]
            - heading [level=2] [ref=e335]: Rs. 359
            - paragraph [ref=e336]:
              - text: Half Sleeves Top Schiffli Detailing - Pink
              - link [ref=e337] [cursor=pointer]:
                - img [ref=e339]
                - text: Sleeved Tops
            - generic [ref=e341] [cursor=pointer]:
              - generic [ref=e342]: 
              - text: Add to cart
          - generic [ref=e343]:
            - heading [level=2] [ref=e344]: Rs. 359
            - paragraph [ref=e345]: Half Sleeves Top Schiffli Detailing - Pink
            - generic [ref=e346] [cursor=pointer]:
              - generic [ref=e347]: 
              - text: Add to cart
        - list [ref=e349]:
          - listitem [ref=e350]:
            - link [ref=e351]:
              - /url: /product_details/12
              - generic [ref=e352]: 
              - text: View Product
      - generic [ref=e354]:
        - generic [ref=e355]:
          - generic [ref=e356]:
            - img [ref=e357]
            - heading [level=2] [ref=e358]: Rs. 278
            - paragraph [ref=e359]: Frozen Tops For Kids
            - generic [ref=e360] [cursor=pointer]:
              - generic [ref=e361]: 
              - text: Add to cart
          - generic [ref=e362]:
            - heading [level=2] [ref=e363]: Rs. 278
            - paragraph [ref=e364]: Frozen Tops For Kids
            - generic [ref=e365] [cursor=pointer]:
              - generic [ref=e366]: 
              - text: Add to cart
        - list [ref=e368]:
          - listitem [ref=e369]:
            - link [ref=e370]:
              - /url: /product_details/13
              - generic [ref=e371]: 
              - text: View Product
      - generic [ref=e373]:
        - generic [ref=e374]:
          - generic [ref=e375]:
            - img [ref=e376]
            - heading [level=2] [ref=e377]: Rs. 679
            - paragraph [ref=e378]:
              - text: Full Sleeves Top Cherry - Pink
              - link [ref=e379] [cursor=pointer]:
                - img [ref=e381]
                - text: Sleeved Tops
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
            - paragraph [ref=e420]:
              - text: Sleeves Top and Short - Blue & Pink
              - link [ref=e421] [cursor=pointer]:
                - img [ref=e423]
                - text: Sleeved Tops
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
            - link [ref=e435]:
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
            - paragraph [ref=e481]:
              - text: Cotton Mull Embroidered Dress
              - link [ref=e482] [cursor=pointer]:
                - img [ref=e484]
                - text: Women's Clothing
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
            - link [ref=e496]:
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
            - link [ref=e515]:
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
            - link [ref=e534]:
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
            - link [ref=e553]:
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
            - link [ref=e572]:
              - /url: /product_details/24
              - generic [ref=e573]: 
              - text: View Product
      - generic [ref=e575]:
        - generic [ref=e576]:
          - generic [ref=e577]:
            - img [ref=e578]
            - heading [level=2] [ref=e579]: Rs. 1299
            - paragraph [ref=e580]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e581] [cursor=pointer]:
              - generic [ref=e582]: 
              - text: Add to cart
          - generic [ref=e583]:
            - heading [level=2] [ref=e584]: Rs. 1299
            - paragraph [ref=e585]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e586] [cursor=pointer]:
              - generic [ref=e587]: 
              - text: Add to cart
        - list [ref=e589]:
          - listitem [ref=e590]:
            - link [ref=e591]:
              - /url: /product_details/28
              - generic [ref=e592]: 
              - text: View Product
      - generic [ref=e594]:
        - generic [ref=e595]:
          - generic [ref=e596]:
            - img [ref=e597]
            - heading [level=2] [ref=e598]: Rs. 1000
            - paragraph [ref=e599]: Green Side Placket Detail T-Shirt
            - generic [ref=e600] [cursor=pointer]:
              - generic [ref=e601]: 
              - text: Add to cart
          - generic [ref=e602]:
            - heading [level=2] [ref=e603]: Rs. 1000
            - paragraph [ref=e604]: Green Side Placket Detail T-Shirt
            - generic [ref=e605] [cursor=pointer]:
              - generic [ref=e606]: 
              - text: Add to cart
        - list [ref=e608]:
          - listitem [ref=e609]:
            - link [ref=e610]:
              - /url: /product_details/29
              - generic [ref=e611]: 
              - text: View Product
      - generic [ref=e613]:
        - generic [ref=e614]:
          - generic [ref=e615]:
            - img [ref=e616]
            - heading [level=2] [ref=e617]: Rs. 1500
            - paragraph [ref=e618]: Premium Polo T-Shirts
            - generic [ref=e619] [cursor=pointer]:
              - generic [ref=e620]: 
              - text: Add to cart
          - generic [ref=e621]:
            - heading [level=2] [ref=e622]: Rs. 1500
            - paragraph [ref=e623]: Premium Polo T-Shirts
            - generic [ref=e624] [cursor=pointer]:
              - generic [ref=e625]: 
              - text: Add to cart
        - list [ref=e627]:
          - listitem [ref=e628]:
            - link [ref=e629]:
              - /url: /product_details/30
              - generic [ref=e630]: 
              - text: View Product
      - generic [ref=e632]:
        - generic [ref=e633]:
          - generic [ref=e634]:
            - img [ref=e635]
            - heading [level=2] [ref=e636]: Rs. 850
            - paragraph [ref=e637]: Pure Cotton Neon Green Tshirt
            - generic [ref=e638] [cursor=pointer]:
              - generic [ref=e639]: 
              - text: Add to cart
          - generic [ref=e640]:
            - heading [level=2] [ref=e641]: Rs. 850
            - paragraph [ref=e642]: Pure Cotton Neon Green Tshirt
            - generic [ref=e643] [cursor=pointer]:
              - generic [ref=e644]: 
              - text: Add to cart
        - list [ref=e646]:
          - listitem [ref=e647]:
            - link [ref=e648]:
              - /url: /product_details/31
              - generic [ref=e649]: 
              - text: View Product
      - generic [ref=e651]:
        - generic [ref=e652]:
          - generic [ref=e653]:
            - img [ref=e654]
            - heading [level=2] [ref=e655]: Rs. 799
            - paragraph [ref=e656]: Soft Stretch Jeans
            - generic [ref=e657] [cursor=pointer]:
              - generic [ref=e658]: 
              - text: Add to cart
          - generic [ref=e659]:
            - heading [level=2] [ref=e660]: Rs. 799
            - paragraph [ref=e661]: Soft Stretch Jeans
            - generic [ref=e662] [cursor=pointer]:
              - generic [ref=e663]: 
              - text: Add to cart
        - list [ref=e665]:
          - listitem [ref=e666]:
            - link [ref=e667]:
              - /url: /product_details/33
              - generic [ref=e668]: 
              - text: View Product
      - generic [ref=e670]:
        - generic [ref=e671]:
          - generic [ref=e672]:
            - img [ref=e673]
            - heading [level=2] [ref=e674]: Rs. 1200
            - paragraph [ref=e675]: Regular Fit Straight Jeans
            - generic [ref=e676] [cursor=pointer]:
              - generic [ref=e677]: 
              - text: Add to cart
          - generic [ref=e678]:
            - heading [level=2] [ref=e679]: Rs. 1200
            - paragraph [ref=e680]: Regular Fit Straight Jeans
            - generic [ref=e681] [cursor=pointer]:
              - generic [ref=e682]: 
              - text: Add to cart
        - list [ref=e684]:
          - listitem [ref=e685]:
            - link [ref=e686]:
              - /url: /product_details/35
              - generic [ref=e687]: 
              - text: View Product
      - generic [ref=e689]:
        - generic [ref=e690]:
          - generic [ref=e691]:
            - img [ref=e692]
            - heading [level=2] [ref=e693]: Rs. 1400
            - paragraph [ref=e694]: Grunt Blue Slim Fit Jeans
            - generic [ref=e695] [cursor=pointer]:
              - generic [ref=e696]: 
              - text: Add to cart
          - generic [ref=e697]:
            - heading [level=2] [ref=e698]: Rs. 1400
            - paragraph [ref=e699]: Grunt Blue Slim Fit Jeans
            - generic [ref=e700] [cursor=pointer]:
              - generic [ref=e701]: 
              - text: Add to cart
        - list [ref=e703]:
          - listitem [ref=e704]:
            - link [ref=e705]:
              - /url: /product_details/37
              - generic [ref=e706]: 
              - text: View Product
      - generic [ref=e708]:
        - generic [ref=e709]:
          - generic [ref=e710]:
            - img [ref=e711]
            - heading [level=2] [ref=e712]: Rs. 2300
            - paragraph [ref=e713]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e714] [cursor=pointer]:
              - generic [ref=e715]: 
              - text: Add to cart
          - generic [ref=e716]:
            - heading [level=2] [ref=e717]: Rs. 2300
            - paragraph [ref=e718]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e719] [cursor=pointer]:
              - generic [ref=e720]: 
              - text: Add to cart
        - list [ref=e722]:
          - listitem [ref=e723]:
            - link [ref=e724]:
              - /url: /product_details/38
              - generic [ref=e725]: 
              - text: View Product
      - generic [ref=e727]:
        - generic [ref=e728]:
          - generic [ref=e729]:
            - img [ref=e730]
            - heading [level=2] [ref=e731]: Rs. 3000
            - paragraph [ref=e732]: Cotton Silk Hand Block Print Saree
            - generic [ref=e733] [cursor=pointer]:
              - generic [ref=e734]: 
              - text: Add to cart
          - generic [ref=e735]:
            - heading [level=2] [ref=e736]: Rs. 3000
            - paragraph [ref=e737]: Cotton Silk Hand Block Print Saree
            - generic [ref=e738] [cursor=pointer]:
              - generic [ref=e739]: 
              - text: Add to cart
        - list [ref=e741]:
          - listitem [ref=e742]:
            - link [ref=e743]:
              - /url: /product_details/39
              - generic [ref=e744]: 
              - text: View Product
      - generic [ref=e746]:
        - generic [ref=e747]:
          - generic [ref=e748]:
            - img [ref=e749]
            - heading [level=2] [ref=e750]: Rs. 3500
            - paragraph [ref=e751]: Rust Red Linen Saree
            - generic [ref=e752] [cursor=pointer]:
              - generic [ref=e753]: 
              - text: Add to cart
          - generic [ref=e754]:
            - heading [level=2] [ref=e755]: Rs. 3500
            - paragraph [ref=e756]: Rust Red Linen Saree
            - generic [ref=e757] [cursor=pointer]:
              - generic [ref=e758]: 
              - text: Add to cart
        - list [ref=e760]:
          - listitem [ref=e761]:
            - link [ref=e762]:
              - /url: /product_details/40
              - generic [ref=e763]: 
              - text: View Product
      - generic [ref=e765]:
        - generic [ref=e766]:
          - generic [ref=e767]:
            - img [ref=e768]
            - heading [level=2] [ref=e769]: Rs. 5000
            - paragraph [ref=e770]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e771] [cursor=pointer]:
              - generic [ref=e772]: 
              - text: Add to cart
          - generic [ref=e773]:
            - heading [level=2] [ref=e774]: Rs. 5000
            - paragraph [ref=e775]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e776] [cursor=pointer]:
              - generic [ref=e777]: 
              - text: Add to cart
        - list [ref=e779]:
          - listitem [ref=e780]:
            - link [ref=e781]:
              - /url: /product_details/41
              - generic [ref=e782]: 
              - text: View Product
      - generic [ref=e784]:
        - generic [ref=e785]:
          - generic [ref=e786]:
            - img [ref=e787]
            - heading [level=2] [ref=e788]: Rs. 1400
            - paragraph [ref=e789]: Lace Top For Women
            - generic [ref=e790] [cursor=pointer]:
              - generic [ref=e791]: 
              - text: Add to cart
          - generic [ref=e792]:
            - heading [level=2] [ref=e793]: Rs. 1400
            - paragraph [ref=e794]: Lace Top For Women
            - generic [ref=e795] [cursor=pointer]:
              - generic [ref=e796]: 
              - text: Add to cart
        - list [ref=e798]:
          - listitem [ref=e799]:
            - link [ref=e800]:
              - /url: /product_details/42
              - generic [ref=e801]: 
              - text: View Product
      - generic [ref=e803]:
        - generic [ref=e804]:
          - generic [ref=e805]:
            - img [ref=e806]
            - heading [level=2] [ref=e807]: Rs. 1389
            - paragraph [ref=e808]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e809] [cursor=pointer]:
              - generic [ref=e810]: 
              - text: Add to cart
          - generic [ref=e811]:
            - heading [level=2] [ref=e812]: Rs. 1389
            - paragraph [ref=e813]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e814] [cursor=pointer]:
              - generic [ref=e815]: 
              - text: Add to cart
        - list [ref=e817]:
          - listitem [ref=e818]:
            - link [ref=e819]:
              - /url: /product_details/43
              - generic [ref=e820]: 
              - text: View Product
  - insertion [ref=e822]
  - contentinfo [ref=e824]:
    - generic [ref=e829]:
      - heading [level=2] [ref=e830]: Subscription
      - generic [ref=e831]:
        - textbox [ref=e832]:
          - /placeholder: Your email address
        - button [ref=e833] [cursor=pointer]:
          - generic [ref=e834]: 
        - paragraph [ref=e835]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e839]: Copyright © 2021 All rights reserved
  - link [ref=e840]:
    - /url: "#top"
    - generic [ref=e841]: 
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
> 41 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
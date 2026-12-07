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
          - link [ref=e53] [cursor=pointer]:
            - /url: "#Women"
            - generic [ref=e55]: 
            - text: Women
        - heading [level=4] [ref=e58]:
          - link [ref=e59] [cursor=pointer]:
            - /url: "#Men"
            - generic [ref=e61]: 
            - text: Men
        - heading [level=4] [ref=e64]:
          - link [ref=e65] [cursor=pointer]:
            - /url: "#Kids"
            - generic [ref=e67]: 
            - text: Kids
      - insertion [ref=e69]:
        - generic [ref=e72]:
          - heading [level=2] [ref=e74]: Discover more
          - link [ref=e75] [cursor=pointer]:
            - generic [ref=e76]: Men's Clothing
            - img [ref=e78]
          - link [ref=e80] [cursor=pointer]:
            - generic [ref=e81]: Kids' Clothing
            - img [ref=e83]
          - link [ref=e85] [cursor=pointer]:
            - generic [ref=e86]: Product Cart Management
            - img [ref=e88]
          - link [ref=e90] [cursor=pointer]:
            - generic [ref=e91]: Product View Details
            - img [ref=e93]
          - link [ref=e95] [cursor=pointer]:
            - generic [ref=e96]: T-Shirts
            - img [ref=e98]
          - link [ref=e100] [cursor=pointer]:
            - generic [ref=e101]: T SHIRT
            - img [ref=e103]
          - link [ref=e105] [cursor=pointer]:
            - generic [ref=e106]: T-Shirt
            - img [ref=e108]
          - link [ref=e110] [cursor=pointer]:
            - generic [ref=e111]: Shop T-Shirts
            - img [ref=e113]
      - generic [ref=e115]:
        - heading [level=2] [ref=e116]: Brands
        - list [ref=e118]:
          - listitem [ref=e119]:
            - link [ref=e120] [cursor=pointer]:
              - /url: /brand_products/Polo
              - generic [ref=e121]: (6)
              - text: Polo
          - listitem [ref=e122]:
            - link [ref=e123] [cursor=pointer]:
              - /url: /brand_products/H&M
              - generic [ref=e124]: (5)
              - text: H&M
          - listitem [ref=e125]:
            - link [ref=e126] [cursor=pointer]:
              - /url: /brand_products/Madame
              - generic [ref=e127]: (5)
              - text: Madame
          - listitem [ref=e128]:
            - link [ref=e129] [cursor=pointer]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e130]: (3)
              - text: Mast & Harbour
          - listitem [ref=e131]:
            - link [ref=e132] [cursor=pointer]:
              - /url: /brand_products/Babyhug
              - generic [ref=e133]: (4)
              - text: Babyhug
          - listitem [ref=e134]:
            - link [ref=e135] [cursor=pointer]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e136]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e137]:
            - link [ref=e138] [cursor=pointer]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e139]: (3)
              - text: Kookie Kids
          - listitem [ref=e140]:
            - link [ref=e141] [cursor=pointer]:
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
            - link [ref=e163] [cursor=pointer]:
              - /url: /product_details/1
              - generic [ref=e164]: 
              - text: View Product
      - generic [ref=e166]:
        - generic [ref=e167]:
          - generic [ref=e168]:
            - img [ref=e169]
            - heading [level=2] [ref=e170]: Rs. 400
            - paragraph [ref=e171]:
              - link [ref=e172] [cursor=pointer]:
                - /url: "#"
                - img [ref=e173]
                - text: Men
              - link [ref=e175] [cursor=pointer]:
                - /url: "#"
                - img [ref=e176]
                - text: Tshirt
              - link [ref=e178] [cursor=pointer]:
                - img [ref=e180]
                - text: T-Shirt Collection
            - generic [ref=e182] [cursor=pointer]:
              - generic [ref=e183]: 
              - text: Add to cart
          - generic [ref=e184]:
            - heading [level=2] [ref=e185]: Rs. 400
            - paragraph [ref=e186]: Men Tshirt
            - generic [ref=e187] [cursor=pointer]:
              - generic [ref=e188]: 
              - text: Add to cart
        - list [ref=e190]:
          - listitem [ref=e191]:
            - link [ref=e192] [cursor=pointer]:
              - /url: /product_details/2
              - generic [ref=e193]: 
              - text: View Product
      - generic [ref=e195]:
        - generic [ref=e196]:
          - generic [ref=e197]:
            - img [ref=e198]
            - heading [level=2] [ref=e199]: Rs. 1000
            - paragraph [ref=e200]:
              - text: Sleeveless
              - link [ref=e201] [cursor=pointer]:
                - /url: "#"
                - img [ref=e202]
                - text: Dress
            - generic [ref=e204] [cursor=pointer]:
              - generic [ref=e205]: 
              - text: Add to cart
          - generic [ref=e206]:
            - heading [level=2] [ref=e207]: Rs. 1000
            - paragraph [ref=e208]: Sleeveless Dress
            - generic [ref=e209] [cursor=pointer]:
              - generic [ref=e210]: 
              - text: Add to cart
        - list [ref=e212]:
          - listitem [ref=e213]:
            - link [ref=e214] [cursor=pointer]:
              - /url: /product_details/3
              - generic [ref=e215]: 
              - text: View Product
      - generic [ref=e217]:
        - generic [ref=e218]:
          - generic [ref=e219]:
            - img [ref=e220]
            - heading [level=2] [ref=e221]: Rs. 1500
            - paragraph [ref=e222]: Stylish Dress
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
            - link [ref=e233] [cursor=pointer]:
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
            - link [ref=e252] [cursor=pointer]:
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
            - link [ref=e271] [cursor=pointer]:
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
            - link [ref=e290] [cursor=pointer]:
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
            - link [ref=e309] [cursor=pointer]:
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
            - link [ref=e328] [cursor=pointer]:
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
                - text: Browse Clothing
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
            - link [ref=e351] [cursor=pointer]:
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
            - link [ref=e370] [cursor=pointer]:
              - /url: /product_details/13
              - generic [ref=e371]: 
              - text: View Product
      - generic [ref=e373]:
        - generic [ref=e374]:
          - generic [ref=e375]:
            - img [ref=e376]
            - heading [level=2] [ref=e377]: Rs. 679
            - paragraph [ref=e378]: Full Sleeves Top Cherry - Pink
            - generic [ref=e379] [cursor=pointer]:
              - generic [ref=e380]: 
              - text: Add to cart
          - generic [ref=e381]:
            - heading [level=2] [ref=e382]: Rs. 679
            - paragraph [ref=e383]: Full Sleeves Top Cherry - Pink
            - generic [ref=e384] [cursor=pointer]:
              - generic [ref=e385]: 
              - text: Add to cart
        - list [ref=e387]:
          - listitem [ref=e388]:
            - link [ref=e389] [cursor=pointer]:
              - /url: /product_details/14
              - generic [ref=e390]: 
              - text: View Product
      - generic [ref=e392]:
        - generic [ref=e393]:
          - generic [ref=e394]:
            - img [ref=e395]
            - heading [level=2] [ref=e396]: Rs. 315
            - paragraph [ref=e397]: Printed Off Shoulder Top - White
            - generic [ref=e398] [cursor=pointer]:
              - generic [ref=e399]: 
              - text: Add to cart
          - generic [ref=e400]:
            - heading [level=2] [ref=e401]: Rs. 315
            - paragraph [ref=e402]: Printed Off Shoulder Top - White
            - generic [ref=e403] [cursor=pointer]:
              - generic [ref=e404]: 
              - text: Add to cart
        - list [ref=e406]:
          - listitem [ref=e407]:
            - link [ref=e408] [cursor=pointer]:
              - /url: /product_details/15
              - generic [ref=e409]: 
              - text: View Product
      - generic [ref=e411]:
        - generic [ref=e412]:
          - generic [ref=e413]:
            - img [ref=e414]
            - heading [level=2] [ref=e415]: Rs. 478
            - paragraph [ref=e416]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e417] [cursor=pointer]:
              - generic [ref=e418]: 
              - text: Add to cart
          - generic [ref=e419]:
            - heading [level=2] [ref=e420]: Rs. 478
            - paragraph [ref=e421]: Sleeves Top and Short - Blue & Pink
            - generic [ref=e422] [cursor=pointer]:
              - generic [ref=e423]: 
              - text: Add to cart
        - list [ref=e425]:
          - listitem [ref=e426]:
            - link [ref=e427] [cursor=pointer]:
              - /url: /product_details/16
              - generic [ref=e428]: 
              - text: View Product
      - generic [ref=e430]:
        - generic [ref=e431]:
          - generic [ref=e432]:
            - img [ref=e433]
            - heading [level=2] [ref=e434]: Rs. 1200
            - paragraph [ref=e435]: Little Girls Mr. Panda Shirt
            - generic [ref=e436] [cursor=pointer]:
              - generic [ref=e437]: 
              - text: Add to cart
          - generic [ref=e438]:
            - heading [level=2] [ref=e439]: Rs. 1200
            - paragraph [ref=e440]: Little Girls Mr. Panda Shirt
            - generic [ref=e441] [cursor=pointer]:
              - generic [ref=e442]: 
              - text: Add to cart
        - list [ref=e444]:
          - listitem [ref=e445]:
            - link [ref=e446] [cursor=pointer]:
              - /url: /product_details/18
              - generic [ref=e447]: 
              - text: View Product
      - generic [ref=e449]:
        - generic [ref=e450]:
          - generic [ref=e451]:
            - img [ref=e452]
            - heading [level=2] [ref=e453]: Rs. 1050
            - paragraph [ref=e454]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e455] [cursor=pointer]:
              - generic [ref=e456]: 
              - text: Add to cart
          - generic [ref=e457]:
            - heading [level=2] [ref=e458]: Rs. 1050
            - paragraph [ref=e459]: Sleeveless Unicorn Patch Gown - Pink
            - generic [ref=e460] [cursor=pointer]:
              - generic [ref=e461]: 
              - text: Add to cart
        - list [ref=e463]:
          - listitem [ref=e464]:
            - link [ref=e465] [cursor=pointer]:
              - /url: /product_details/19
              - generic [ref=e466]: 
              - text: View Product
      - generic [ref=e468]:
        - generic [ref=e469]:
          - generic [ref=e470]:
            - img [ref=e471]
            - heading [level=2] [ref=e472]: Rs. 1190
            - paragraph [ref=e473]: Cotton Mull Embroidered Dress
            - generic [ref=e474] [cursor=pointer]:
              - generic [ref=e475]: 
              - text: Add to cart
          - generic [ref=e476]:
            - heading [level=2] [ref=e477]: Rs. 1190
            - paragraph [ref=e478]: Cotton Mull Embroidered Dress
            - generic [ref=e479] [cursor=pointer]:
              - generic [ref=e480]: 
              - text: Add to cart
        - list [ref=e482]:
          - listitem [ref=e483]:
            - link [ref=e484] [cursor=pointer]:
              - /url: /product_details/20
              - generic [ref=e485]: 
              - text: View Product
      - generic [ref=e487]:
        - generic [ref=e488]:
          - generic [ref=e489]:
            - img [ref=e490]
            - heading [level=2] [ref=e491]: Rs. 1530
            - paragraph [ref=e492]: Blue Cotton Indie Mickey Dress
            - generic [ref=e493] [cursor=pointer]:
              - generic [ref=e494]: 
              - text: Add to cart
          - generic [ref=e495]:
            - heading [level=2] [ref=e496]: Rs. 1530
            - paragraph [ref=e497]: Blue Cotton Indie Mickey Dress
            - generic [ref=e498] [cursor=pointer]:
              - generic [ref=e499]: 
              - text: Add to cart
        - list [ref=e501]:
          - listitem [ref=e502]:
            - link [ref=e503] [cursor=pointer]:
              - /url: /product_details/21
              - generic [ref=e504]: 
              - text: View Product
      - generic [ref=e506]:
        - generic [ref=e507]:
          - generic [ref=e508]:
            - img [ref=e509]
            - heading [level=2] [ref=e510]: Rs. 1600
            - paragraph [ref=e511]:
              - text: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - link [ref=e512] [cursor=pointer]:
                - img [ref=e514]
                - text: Women's Clothing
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
            - link [ref=e526] [cursor=pointer]:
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
            - link [ref=e545] [cursor=pointer]:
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
            - link [ref=e564] [cursor=pointer]:
              - /url: /product_details/24
              - generic [ref=e565]: 
              - text: View Product
      - generic [ref=e567]:
        - generic [ref=e568]:
          - generic [ref=e569]:
            - img [ref=e570]
            - heading [level=2] [ref=e571]: Rs. 1299
            - paragraph [ref=e572]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e573] [cursor=pointer]:
              - generic [ref=e574]: 
              - text: Add to cart
          - generic [ref=e575]:
            - heading [level=2] [ref=e576]: Rs. 1299
            - paragraph [ref=e577]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e578] [cursor=pointer]:
              - generic [ref=e579]: 
              - text: Add to cart
        - list [ref=e581]:
          - listitem [ref=e582]:
            - link [ref=e583] [cursor=pointer]:
              - /url: /product_details/28
              - generic [ref=e584]: 
              - text: View Product
      - generic [ref=e586]:
        - generic [ref=e587]:
          - generic [ref=e588]:
            - img [ref=e589]
            - heading [level=2] [ref=e590]: Rs. 1000
            - paragraph [ref=e591]:
              - text: Green Side Placket Detail T-Shirt
              - link [ref=e592] [cursor=pointer]:
                - img [ref=e594]
                - text: T-Shirt Collection
            - generic [ref=e596] [cursor=pointer]:
              - generic [ref=e597]: 
              - text: Add to cart
          - generic [ref=e598]:
            - heading [level=2] [ref=e599]: Rs. 1000
            - paragraph [ref=e600]: Green Side Placket Detail T-Shirt
            - generic [ref=e601] [cursor=pointer]:
              - generic [ref=e602]: 
              - text: Add to cart
        - list [ref=e604]:
          - listitem [ref=e605]:
            - link [ref=e606] [cursor=pointer]:
              - /url: /product_details/29
              - generic [ref=e607]: 
              - text: View Product
      - generic [ref=e609]:
        - generic [ref=e610]:
          - generic [ref=e611]:
            - img [ref=e612]
            - heading [level=2] [ref=e613]: Rs. 1500
            - paragraph [ref=e614]: Premium Polo T-Shirts
            - generic [ref=e615] [cursor=pointer]:
              - generic [ref=e616]: 
              - text: Add to cart
          - generic [ref=e617]:
            - heading [level=2] [ref=e618]: Rs. 1500
            - paragraph [ref=e619]: Premium Polo T-Shirts
            - generic [ref=e620] [cursor=pointer]:
              - generic [ref=e621]: 
              - text: Add to cart
        - list [ref=e623]:
          - listitem [ref=e624]:
            - link [ref=e625] [cursor=pointer]:
              - /url: /product_details/30
              - generic [ref=e626]: 
              - text: View Product
      - generic [ref=e628]:
        - generic [ref=e629]:
          - generic [ref=e630]:
            - img [ref=e631]
            - heading [level=2] [ref=e632]: Rs. 850
            - paragraph [ref=e633]: Pure Cotton Neon Green Tshirt
            - generic [ref=e634] [cursor=pointer]:
              - generic [ref=e635]: 
              - text: Add to cart
          - generic [ref=e636]:
            - heading [level=2] [ref=e637]: Rs. 850
            - paragraph [ref=e638]: Pure Cotton Neon Green Tshirt
            - generic [ref=e639] [cursor=pointer]:
              - generic [ref=e640]: 
              - text: Add to cart
        - list [ref=e642]:
          - listitem [ref=e643]:
            - link [ref=e644] [cursor=pointer]:
              - /url: /product_details/31
              - generic [ref=e645]: 
              - text: View Product
      - generic [ref=e647]:
        - generic [ref=e648]:
          - generic [ref=e649]:
            - img [ref=e650]
            - heading [level=2] [ref=e651]: Rs. 799
            - paragraph [ref=e652]: Soft Stretch Jeans
            - generic [ref=e653] [cursor=pointer]:
              - generic [ref=e654]: 
              - text: Add to cart
          - generic [ref=e655]:
            - heading [level=2] [ref=e656]: Rs. 799
            - paragraph [ref=e657]: Soft Stretch Jeans
            - generic [ref=e658] [cursor=pointer]:
              - generic [ref=e659]: 
              - text: Add to cart
        - list [ref=e661]:
          - listitem [ref=e662]:
            - link [ref=e663] [cursor=pointer]:
              - /url: /product_details/33
              - generic [ref=e664]: 
              - text: View Product
      - generic [ref=e666]:
        - generic [ref=e667]:
          - generic [ref=e668]:
            - img [ref=e669]
            - heading [level=2] [ref=e670]: Rs. 1200
            - paragraph [ref=e671]: Regular Fit Straight Jeans
            - generic [ref=e672] [cursor=pointer]:
              - generic [ref=e673]: 
              - text: Add to cart
          - generic [ref=e674]:
            - heading [level=2] [ref=e675]: Rs. 1200
            - paragraph [ref=e676]: Regular Fit Straight Jeans
            - generic [ref=e677] [cursor=pointer]:
              - generic [ref=e678]: 
              - text: Add to cart
        - list [ref=e680]:
          - listitem [ref=e681]:
            - link [ref=e682] [cursor=pointer]:
              - /url: /product_details/35
              - generic [ref=e683]: 
              - text: View Product
      - generic [ref=e685]:
        - generic [ref=e686]:
          - generic [ref=e687]:
            - img [ref=e688]
            - heading [level=2] [ref=e689]: Rs. 1400
            - paragraph [ref=e690]: Grunt Blue Slim Fit Jeans
            - generic [ref=e691] [cursor=pointer]:
              - generic [ref=e692]: 
              - text: Add to cart
          - generic [ref=e693]:
            - heading [level=2] [ref=e694]: Rs. 1400
            - paragraph [ref=e695]: Grunt Blue Slim Fit Jeans
            - generic [ref=e696] [cursor=pointer]:
              - generic [ref=e697]: 
              - text: Add to cart
        - list [ref=e699]:
          - listitem [ref=e700]:
            - link [ref=e701] [cursor=pointer]:
              - /url: /product_details/37
              - generic [ref=e702]: 
              - text: View Product
      - generic [ref=e704]:
        - generic [ref=e705]:
          - generic [ref=e706]:
            - img [ref=e707]
            - heading [level=2] [ref=e708]: Rs. 2300
            - paragraph [ref=e709]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e710] [cursor=pointer]:
              - generic [ref=e711]: 
              - text: Add to cart
          - generic [ref=e712]:
            - heading [level=2] [ref=e713]: Rs. 2300
            - paragraph [ref=e714]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e715] [cursor=pointer]:
              - generic [ref=e716]: 
              - text: Add to cart
        - list [ref=e718]:
          - listitem [ref=e719]:
            - link [ref=e720] [cursor=pointer]:
              - /url: /product_details/38
              - generic [ref=e721]: 
              - text: View Product
      - generic [ref=e723]:
        - generic [ref=e724]:
          - generic [ref=e725]:
            - img [ref=e726]
            - heading [level=2] [ref=e727]: Rs. 3000
            - paragraph [ref=e728]: Cotton Silk Hand Block Print Saree
            - generic [ref=e729] [cursor=pointer]:
              - generic [ref=e730]: 
              - text: Add to cart
          - generic [ref=e731]:
            - heading [level=2] [ref=e732]: Rs. 3000
            - paragraph [ref=e733]: Cotton Silk Hand Block Print Saree
            - generic [ref=e734] [cursor=pointer]:
              - generic [ref=e735]: 
              - text: Add to cart
        - list [ref=e737]:
          - listitem [ref=e738]:
            - link [ref=e739] [cursor=pointer]:
              - /url: /product_details/39
              - generic [ref=e740]: 
              - text: View Product
      - generic [ref=e742]:
        - generic [ref=e743]:
          - generic [ref=e744]:
            - img [ref=e745]
            - heading [level=2] [ref=e746]: Rs. 3500
            - paragraph [ref=e747]: Rust Red Linen Saree
            - generic [ref=e748] [cursor=pointer]:
              - generic [ref=e749]: 
              - text: Add to cart
          - generic [ref=e750]:
            - heading [level=2] [ref=e751]: Rs. 3500
            - paragraph [ref=e752]: Rust Red Linen Saree
            - generic [ref=e753] [cursor=pointer]:
              - generic [ref=e754]: 
              - text: Add to cart
        - list [ref=e756]:
          - listitem [ref=e757]:
            - link [ref=e758] [cursor=pointer]:
              - /url: /product_details/40
              - generic [ref=e759]: 
              - text: View Product
      - generic [ref=e761]:
        - generic [ref=e762]:
          - generic [ref=e763]:
            - img [ref=e764]
            - heading [level=2] [ref=e765]: Rs. 5000
            - paragraph [ref=e766]:
              - text: Beautiful Peacock Blue Cotton Linen Saree
              - link [ref=e767] [cursor=pointer]:
                - img [ref=e769]
                - text: Saree Collection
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
            - link [ref=e781] [cursor=pointer]:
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
            - link [ref=e800] [cursor=pointer]:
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
            - link [ref=e819] [cursor=pointer]:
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
  - link [ref=e840] [cursor=pointer]:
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
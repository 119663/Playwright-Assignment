# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> View product details
- Location: tests/ui/products.spec.ts:23:5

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
            - generic [ref=e76]: Men's T-shirts
            - img [ref=e78]
          - link [ref=e80] [cursor=pointer]:
            - generic [ref=e81]: Frozen Tops For Kids
            - img [ref=e83]
          - link [ref=e85] [cursor=pointer]:
            - generic [ref=e86]: Little Girls Mr. Panda Shirt
            - img [ref=e88]
          - link [ref=e90] [cursor=pointer]:
            - generic [ref=e91]: Girl's Shirts
            - img [ref=e93]
          - link [ref=e95] [cursor=pointer]:
            - generic [ref=e96]: Sleeveless Unicorn Patch Gown - Pink
            - img [ref=e98]
          - link [ref=e100] [cursor=pointer]:
            - generic [ref=e101]: Kids' Dresses
            - img [ref=e103]
          - link [ref=e105] [cursor=pointer]:
            - generic [ref=e106]: API testing
            - img [ref=e108]
          - link [ref=e110] [cursor=pointer]:
            - generic [ref=e111]: Automation Practice Website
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
            - paragraph [ref=e152]:
              - link [ref=e153] [cursor=pointer]:
                - /url: "#"
                - img [ref=e154]
                - text: Blue Top
            - generic [ref=e156] [cursor=pointer]:
              - generic [ref=e157]: 
              - text: Add to cart
          - generic [ref=e158]:
            - heading [level=2] [ref=e159]: Rs. 500
            - paragraph [ref=e160]: Blue Top
            - generic [ref=e161] [cursor=pointer]:
              - generic [ref=e162]: 
              - text: Add to cart
        - list [ref=e164]:
          - listitem [ref=e165]:
            - link [ref=e166] [cursor=pointer]:
              - /url: /product_details/1
              - generic [ref=e167]: 
              - text: View Product
      - generic [ref=e169]:
        - generic [ref=e170]:
          - generic [ref=e171]:
            - img [ref=e172]
            - heading [level=2] [ref=e173]: Rs. 400
            - paragraph [ref=e174]:
              - link [ref=e175] [cursor=pointer]:
                - /url: "#"
                - img [ref=e176]
                - text: Men Tshirt
            - generic [ref=e178] [cursor=pointer]:
              - generic [ref=e179]: 
              - text: Add to cart
          - generic [ref=e180]:
            - heading [level=2] [ref=e181]: Rs. 400
            - paragraph [ref=e182]: Men Tshirt
            - generic [ref=e183] [cursor=pointer]:
              - generic [ref=e184]: 
              - text: Add to cart
        - list [ref=e186]:
          - listitem [ref=e187]:
            - link [ref=e188] [cursor=pointer]:
              - /url: /product_details/2
              - generic [ref=e189]: 
              - text: View Product
      - generic [ref=e191]:
        - generic [ref=e192]:
          - generic [ref=e193]:
            - img [ref=e194]
            - heading [level=2] [ref=e195]: Rs. 1000
            - paragraph [ref=e196]:
              - link [ref=e197] [cursor=pointer]:
                - /url: "#"
                - img [ref=e198]
                - text: Sleeveless Dress
            - generic [ref=e200] [cursor=pointer]:
              - generic [ref=e201]: 
              - text: Add to cart
          - generic [ref=e202]:
            - heading [level=2] [ref=e203]: Rs. 1000
            - paragraph [ref=e204]: Sleeveless Dress
            - generic [ref=e205] [cursor=pointer]:
              - generic [ref=e206]: 
              - text: Add to cart
        - list [ref=e208]:
          - listitem [ref=e209]:
            - link [ref=e210] [cursor=pointer]:
              - /url: /product_details/3
              - generic [ref=e211]: 
              - text: View Product
      - generic [ref=e213]:
        - generic [ref=e214]:
          - generic [ref=e215]:
            - img [ref=e216]
            - heading [level=2] [ref=e217]: Rs. 1500
            - paragraph [ref=e218]:
              - text: Stylish Dress
              - link [ref=e219] [cursor=pointer]:
                - img [ref=e221]
                - text: Women's Clothing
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
            - paragraph [ref=e511]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e512] [cursor=pointer]:
              - generic [ref=e513]: 
              - text: Add to cart
          - generic [ref=e514]:
            - heading [level=2] [ref=e515]: Rs. 1600
            - paragraph [ref=e516]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
            - generic [ref=e517] [cursor=pointer]:
              - generic [ref=e518]: 
              - text: Add to cart
        - list [ref=e520]:
          - listitem [ref=e521]:
            - link [ref=e522] [cursor=pointer]:
              - /url: /product_details/22
              - generic [ref=e523]: 
              - text: View Product
      - generic [ref=e525]:
        - generic [ref=e526]:
          - generic [ref=e527]:
            - img [ref=e528]
            - heading [level=2] [ref=e529]: Rs. 1100
            - paragraph [ref=e530]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e531] [cursor=pointer]:
              - generic [ref=e532]: 
              - text: Add to cart
          - generic [ref=e533]:
            - heading [level=2] [ref=e534]: Rs. 1100
            - paragraph [ref=e535]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
            - generic [ref=e536] [cursor=pointer]:
              - generic [ref=e537]: 
              - text: Add to cart
        - list [ref=e539]:
          - listitem [ref=e540]:
            - link [ref=e541] [cursor=pointer]:
              - /url: /product_details/23
              - generic [ref=e542]: 
              - text: View Product
      - generic [ref=e544]:
        - generic [ref=e545]:
          - generic [ref=e546]:
            - img [ref=e547]
            - heading [level=2] [ref=e548]: Rs. 849
            - paragraph [ref=e549]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e550] [cursor=pointer]:
              - generic [ref=e551]: 
              - text: Add to cart
          - generic [ref=e552]:
            - heading [level=2] [ref=e553]: Rs. 849
            - paragraph [ref=e554]: Colour Blocked Shirt – Sky Blue
            - generic [ref=e555] [cursor=pointer]:
              - generic [ref=e556]: 
              - text: Add to cart
        - list [ref=e558]:
          - listitem [ref=e559]:
            - link [ref=e560] [cursor=pointer]:
              - /url: /product_details/24
              - generic [ref=e561]: 
              - text: View Product
      - generic [ref=e563]:
        - generic [ref=e564]:
          - generic [ref=e565]:
            - img [ref=e566]
            - heading [level=2] [ref=e567]: Rs. 1299
            - paragraph [ref=e568]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e569] [cursor=pointer]:
              - generic [ref=e570]: 
              - text: Add to cart
          - generic [ref=e571]:
            - heading [level=2] [ref=e572]: Rs. 1299
            - paragraph [ref=e573]: Pure Cotton V-Neck T-Shirt
            - generic [ref=e574] [cursor=pointer]:
              - generic [ref=e575]: 
              - text: Add to cart
        - list [ref=e577]:
          - listitem [ref=e578]:
            - link [ref=e579] [cursor=pointer]:
              - /url: /product_details/28
              - generic [ref=e580]: 
              - text: View Product
      - generic [ref=e582]:
        - generic [ref=e583]:
          - generic [ref=e584]:
            - img [ref=e585]
            - heading [level=2] [ref=e586]: Rs. 1000
            - paragraph [ref=e587]: Green Side Placket Detail T-Shirt
            - generic [ref=e588] [cursor=pointer]:
              - generic [ref=e589]: 
              - text: Add to cart
          - generic [ref=e590]:
            - heading [level=2] [ref=e591]: Rs. 1000
            - paragraph [ref=e592]: Green Side Placket Detail T-Shirt
            - generic [ref=e593] [cursor=pointer]:
              - generic [ref=e594]: 
              - text: Add to cart
        - list [ref=e596]:
          - listitem [ref=e597]:
            - link [ref=e598] [cursor=pointer]:
              - /url: /product_details/29
              - generic [ref=e599]: 
              - text: View Product
      - generic [ref=e601]:
        - generic [ref=e602]:
          - generic [ref=e603]:
            - img [ref=e604]
            - heading [level=2] [ref=e605]: Rs. 1500
            - paragraph [ref=e606]: Premium Polo T-Shirts
            - generic [ref=e607] [cursor=pointer]:
              - generic [ref=e608]: 
              - text: Add to cart
          - generic [ref=e609]:
            - heading [level=2] [ref=e610]: Rs. 1500
            - paragraph [ref=e611]: Premium Polo T-Shirts
            - generic [ref=e612] [cursor=pointer]:
              - generic [ref=e613]: 
              - text: Add to cart
        - list [ref=e615]:
          - listitem [ref=e616]:
            - link [ref=e617] [cursor=pointer]:
              - /url: /product_details/30
              - generic [ref=e618]: 
              - text: View Product
      - generic [ref=e620]:
        - generic [ref=e621]:
          - generic [ref=e622]:
            - img [ref=e623]
            - heading [level=2] [ref=e624]: Rs. 850
            - paragraph [ref=e625]: Pure Cotton Neon Green Tshirt
            - generic [ref=e626] [cursor=pointer]:
              - generic [ref=e627]: 
              - text: Add to cart
          - generic [ref=e628]:
            - heading [level=2] [ref=e629]: Rs. 850
            - paragraph [ref=e630]: Pure Cotton Neon Green Tshirt
            - generic [ref=e631] [cursor=pointer]:
              - generic [ref=e632]: 
              - text: Add to cart
        - list [ref=e634]:
          - listitem [ref=e635]:
            - link [ref=e636] [cursor=pointer]:
              - /url: /product_details/31
              - generic [ref=e637]: 
              - text: View Product
      - generic [ref=e639]:
        - generic [ref=e640]:
          - generic [ref=e641]:
            - img [ref=e642]
            - heading [level=2] [ref=e643]: Rs. 799
            - paragraph [ref=e644]: Soft Stretch Jeans
            - generic [ref=e645] [cursor=pointer]:
              - generic [ref=e646]: 
              - text: Add to cart
          - generic [ref=e647]:
            - heading [level=2] [ref=e648]: Rs. 799
            - paragraph [ref=e649]: Soft Stretch Jeans
            - generic [ref=e650] [cursor=pointer]:
              - generic [ref=e651]: 
              - text: Add to cart
        - list [ref=e653]:
          - listitem [ref=e654]:
            - link [ref=e655] [cursor=pointer]:
              - /url: /product_details/33
              - generic [ref=e656]: 
              - text: View Product
      - generic [ref=e658]:
        - generic [ref=e659]:
          - generic [ref=e660]:
            - img [ref=e661]
            - heading [level=2] [ref=e662]: Rs. 1200
            - paragraph [ref=e663]: Regular Fit Straight Jeans
            - generic [ref=e664] [cursor=pointer]:
              - generic [ref=e665]: 
              - text: Add to cart
          - generic [ref=e666]:
            - heading [level=2] [ref=e667]: Rs. 1200
            - paragraph [ref=e668]: Regular Fit Straight Jeans
            - generic [ref=e669] [cursor=pointer]:
              - generic [ref=e670]: 
              - text: Add to cart
        - list [ref=e672]:
          - listitem [ref=e673]:
            - link [ref=e674] [cursor=pointer]:
              - /url: /product_details/35
              - generic [ref=e675]: 
              - text: View Product
      - generic [ref=e677]:
        - generic [ref=e678]:
          - generic [ref=e679]:
            - img [ref=e680]
            - heading [level=2] [ref=e681]: Rs. 1400
            - paragraph [ref=e682]: Grunt Blue Slim Fit Jeans
            - generic [ref=e683] [cursor=pointer]:
              - generic [ref=e684]: 
              - text: Add to cart
          - generic [ref=e685]:
            - heading [level=2] [ref=e686]: Rs. 1400
            - paragraph [ref=e687]: Grunt Blue Slim Fit Jeans
            - generic [ref=e688] [cursor=pointer]:
              - generic [ref=e689]: 
              - text: Add to cart
        - list [ref=e691]:
          - listitem [ref=e692]:
            - link [ref=e693] [cursor=pointer]:
              - /url: /product_details/37
              - generic [ref=e694]: 
              - text: View Product
      - generic [ref=e696]:
        - generic [ref=e697]:
          - generic [ref=e698]:
            - img [ref=e699]
            - heading [level=2] [ref=e700]: Rs. 2300
            - paragraph [ref=e701]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e702] [cursor=pointer]:
              - generic [ref=e703]: 
              - text: Add to cart
          - generic [ref=e704]:
            - heading [level=2] [ref=e705]: Rs. 2300
            - paragraph [ref=e706]: Rose Pink Embroidered Maxi Dress
            - generic [ref=e707] [cursor=pointer]:
              - generic [ref=e708]: 
              - text: Add to cart
        - list [ref=e710]:
          - listitem [ref=e711]:
            - link [ref=e712] [cursor=pointer]:
              - /url: /product_details/38
              - generic [ref=e713]: 
              - text: View Product
      - generic [ref=e715]:
        - generic [ref=e716]:
          - generic [ref=e717]:
            - img [ref=e718]
            - heading [level=2] [ref=e719]: Rs. 3000
            - paragraph [ref=e720]: Cotton Silk Hand Block Print Saree
            - generic [ref=e721] [cursor=pointer]:
              - generic [ref=e722]: 
              - text: Add to cart
          - generic [ref=e723]:
            - heading [level=2] [ref=e724]: Rs. 3000
            - paragraph [ref=e725]: Cotton Silk Hand Block Print Saree
            - generic [ref=e726] [cursor=pointer]:
              - generic [ref=e727]: 
              - text: Add to cart
        - list [ref=e729]:
          - listitem [ref=e730]:
            - link [ref=e731] [cursor=pointer]:
              - /url: /product_details/39
              - generic [ref=e732]: 
              - text: View Product
      - generic [ref=e734]:
        - generic [ref=e735]:
          - generic [ref=e736]:
            - img [ref=e737]
            - heading [level=2] [ref=e738]: Rs. 3500
            - paragraph [ref=e739]: Rust Red Linen Saree
            - generic [ref=e740] [cursor=pointer]:
              - generic [ref=e741]: 
              - text: Add to cart
          - generic [ref=e742]:
            - heading [level=2] [ref=e743]: Rs. 3500
            - paragraph [ref=e744]: Rust Red Linen Saree
            - generic [ref=e745] [cursor=pointer]:
              - generic [ref=e746]: 
              - text: Add to cart
        - list [ref=e748]:
          - listitem [ref=e749]:
            - link [ref=e750] [cursor=pointer]:
              - /url: /product_details/40
              - generic [ref=e751]: 
              - text: View Product
      - generic [ref=e753]:
        - generic [ref=e754]:
          - generic [ref=e755]:
            - img [ref=e756]
            - heading [level=2] [ref=e757]: Rs. 5000
            - paragraph [ref=e758]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e759] [cursor=pointer]:
              - generic [ref=e760]: 
              - text: Add to cart
          - generic [ref=e761]:
            - heading [level=2] [ref=e762]: Rs. 5000
            - paragraph [ref=e763]: Beautiful Peacock Blue Cotton Linen Saree
            - generic [ref=e764] [cursor=pointer]:
              - generic [ref=e765]: 
              - text: Add to cart
        - list [ref=e767]:
          - listitem [ref=e768]:
            - link [ref=e769] [cursor=pointer]:
              - /url: /product_details/41
              - generic [ref=e770]: 
              - text: View Product
      - generic [ref=e772]:
        - generic [ref=e773]:
          - generic [ref=e774]:
            - img [ref=e775]
            - heading [level=2] [ref=e776]: Rs. 1400
            - paragraph [ref=e777]: Lace Top For Women
            - generic [ref=e778] [cursor=pointer]:
              - generic [ref=e779]: 
              - text: Add to cart
          - generic [ref=e780]:
            - heading [level=2] [ref=e781]: Rs. 1400
            - paragraph [ref=e782]: Lace Top For Women
            - generic [ref=e783] [cursor=pointer]:
              - generic [ref=e784]: 
              - text: Add to cart
        - list [ref=e786]:
          - listitem [ref=e787]:
            - link [ref=e788] [cursor=pointer]:
              - /url: /product_details/42
              - generic [ref=e789]: 
              - text: View Product
      - generic [ref=e791]:
        - generic [ref=e792]:
          - generic [ref=e793]:
            - img [ref=e794]
            - heading [level=2] [ref=e795]: Rs. 1389
            - paragraph [ref=e796]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e797] [cursor=pointer]:
              - generic [ref=e798]: 
              - text: Add to cart
          - generic [ref=e799]:
            - heading [level=2] [ref=e800]: Rs. 1389
            - paragraph [ref=e801]: GRAPHIC DESIGN MEN T SHIRT - BLUE
            - generic [ref=e802] [cursor=pointer]:
              - generic [ref=e803]: 
              - text: Add to cart
        - list [ref=e805]:
          - listitem [ref=e806]:
            - link [ref=e807] [cursor=pointer]:
              - /url: /product_details/43
              - generic [ref=e808]: 
              - text: View Product
  - insertion [ref=e810]:
    - generic [ref=e813]:
      - heading [level=2] [ref=e815]: Discover more
      - link [ref=e816] [cursor=pointer]:
        - generic [ref=e817]: Men's Jeans
        - img [ref=e819]
      - link [ref=e821] [cursor=pointer]:
        - generic [ref=e822]: Cotton Mull Embroidered Dress
        - img [ref=e824]
      - link [ref=e826] [cursor=pointer]:
        - generic [ref=e827]: Software Testing Tutorials
        - img [ref=e829]
  - contentinfo [ref=e831]:
    - generic [ref=e836]:
      - heading [level=2] [ref=e837]: Subscription
      - generic [ref=e838]:
        - textbox [ref=e839]:
          - /placeholder: Your email address
        - button [ref=e840] [cursor=pointer]:
          - generic [ref=e841]: 
        - paragraph [ref=e842]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e846]: Copyright © 2021 All rights reserved
  - link [ref=e847] [cursor=pointer]:
    - /url: "#top"
    - generic [ref=e848]: 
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
> 30 |     await expect(page).toHaveTitle('Automation Exercise - Product Details');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
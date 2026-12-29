# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/products.spec.ts >> Search for a product
- Location: tests/ui/products.spec.ts:12:5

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
        - iframe [ref=e89]:
          - iframe [ref=f7e1]:
            - generic [ref=f11e2]:
              - iframe [ref=f11e3] [cursor=pointer]:
                - img [ref=f17e2]
              - link [ref=f11e4]:
                - /url: https://insight.adsrvr.org/track/clk?imp=941cfa2d-08e3-4f39-9ddc-b42232f581d7&ag=ftl82tl&sfe=1d6b254e&sig=MREgMDiEn_Z0c76dc_PA1K5VezwM3R3wOfb8GVWs7l8.&crid=c8x6ilyw&cf=9308887&fq=0&t=1&td_s=www.automationexercise.com&rcats=&mste=&mfld=3&mssi=&mfsi=&sv=google&uhow=54&agsa=&wp=azOlTgAFN2YC2l8GABURt7U89GrW9ZXYEVftTA&rgz=50309&dt=PC&osf=OSX&os=OSX265&br=Safari&svpid=pub-1677597403311019&rlangs=en&mlang=&did=&rcxt=Other&tmpc=-1.3100000000000023&vrtd=&osi=&osv=&daid=&dnr=0&vpb=&crrelr=&npt=&cc=3~KLUv_WPYfRZoAgIFCwDEDC36HJTjCDlPEZ3ctCIy9YHXQgdmdGw4MnRsSLz01g1jOHg2aWx5d2DDye0bNjA50AIx0bOcn7vVAxge9ACM_PGzgOzyPwoxMHFxQXVvakRBOXlWanR0NEZXdVFQNyO-MpgG26lmuxVXMUv7Tz4Ie7x0SxGUbso7Ebx4xK7ZgueXBL2VLPgMkQFE-A7luvDWq56wolCgBQiXGwSoEzzIEzzQEwD9E3sUjj-AFAGgFACwFAC4FADIFADqFPAUkQGyFQDYFQCAFgGqFgJlbiz8UECGtdUVdS4WsNP3FckG2KPxI9TX9G1gbD9sFhtnJRKQAlCAkbg973J4GK5Op51FiEhVeaInS_QUmRqT45KHrSXVEqOFGr6U0c6fcHNw3Wu1Lmkv6bZrLdx8DCON9nCtcBYrMj51k9XFZkWTpKQVODN6qTqY0-aQhkaGU1PnEoSy1Sw7umqRPV1b9rMo2xLf&dur=2~KLUv_SMNLtZUlaUAADiLJ00gct9CAjzF1R3NYQMCLwAC&durs=gI49Yy&bdc=145&mk=Apple&fpa=690&pcm=3&ict=Unknown&said=qqAuojDA9yVjtt4FWuQP7Q&auct=1&tail=1&r=https://adclick.g.doubleclick.net/aclk%3Fsa%3DL%26ai%3DCCyTtTqUza-buFIa-6cYPt6PUkAm-p-f2dPb-j45XwI23ARABIP20npUBYLsGyAEJqAMByAMCqgT1AU_Qx5VK_nowgQK5_U9kSvS8TJ4LTDq2Q2_LLQNY_2T7JJy0-2111N0Q9aoh9PajfGGAoNEcF62IVSqB3h27Sep-IcJ-1Et1Kk7-glD9Fw60CWo7Q_eNR4U_MM_9W3Y0WVHVaEB5D_r2itV6qOXQjR3ePNoK6VtJWrLsQyiIMgV4eTx_MoC714eciE8kIhQHZdxyUthVxI-3NntNKwJqbZtR3NrOMrHNYLPeLEexqZgBhgsa78zRKo8b2xqLInBr6dgPrZmDDrk4rPExfcnbbWi2zivTAJUP2x8TiKItFVGdWgDPxICMZG3GRR_RiPL4pnlDgV6RgAaI__S9w6bqwjWgBiGoB5PYsQKoB5TYsQKoB5XYsQKoB6nrsQKoB6a-G6gHltgbqAeqm7ECqAf_nrECqAffn7ECqAetvrECqAe_07EC2AcA0ggwCIBhEAEyCIqCgICAgIAIOg-AQIDAgICAgKiAAqiDgBhIvf3BOljHk_rozPiYA2AA-gsCCAGADAGqDQJHQuoNEwj00frozPiYAxUGX9oCHbcRFZKIDgnQFQGAFwGyFwQYDFAB%26num%3D1%26sig%3DAOD64_3alsF8lmsblJ-JJQU-l1NYIQHbAw%26adurl%3Dhttps://netshort.onelink.me/XC68?pid=thetradedesk_int&af_siteid=www.automationexercise.com&c=l88elt8&af_c_id=l88elt8&af_adset_id=ftl82tl&af_ad_id=c8x6ilyw&af_click_lookback=7d&clickid=941cfa2d-08e3-4f39-9ddc-b42232f581d7&idfa=&advertising_id=&android_id=&af_sig=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ0aGV0cmFkZWRlc2tfaW50IiwiYXVkIjpbImNsaWNrIl0sInZlciI6InYxIiwiaWF0IjoxNzk4NTQ2NzY2LCJleHAiOjE3OTg1NTAzNjYsImp0aSI6Ijk0MWNmYTJkLTA4ZTMtNGYzOS05ZGRjLWI0MjIzMmY1ODFkNyIsInN1YiI6IlhDNjgiLCJwYXJhbXMiOnsicGlkIjoidGhldHJhZGVkZXNrX2ludCIsImMiOiJsODhlbHQ4IiwiYWZfc2l0ZWlkIjoid3d3LmF1dG9tYXRpb25leGVyY2lzZS5jb20ifX0.lomPiP6I_ZB6EdVudw2nco7AYJwJxWjdNLUQjn6Toas
                - img [ref=f11e5]
      - generic [ref=e90]:
        - heading [level=2] [ref=e91]: Brands
        - list [ref=e93]:
          - listitem [ref=e94]:
            - link [ref=e95]:
              - /url: /brand_products/Polo
              - generic [ref=e96]: (6)
              - text: Polo
          - listitem [ref=e97]:
            - link [ref=e98]:
              - /url: /brand_products/H&M
              - generic [ref=e99]: (5)
              - text: H&M
          - listitem [ref=e100]:
            - link [ref=e101]:
              - /url: /brand_products/Madame
              - generic [ref=e102]: (5)
              - text: Madame
          - listitem [ref=e103]:
            - link [ref=e104]:
              - /url: /brand_products/Mast & Harbour
              - generic [ref=e105]: (3)
              - text: Mast & Harbour
          - listitem [ref=e106]:
            - link [ref=e107]:
              - /url: /brand_products/Babyhug
              - generic [ref=e108]: (4)
              - text: Babyhug
          - listitem [ref=e109]:
            - link [ref=e110]:
              - /url: /brand_products/Allen Solly Junior
              - generic [ref=e111]: (3)
              - text: Allen Solly Junior
          - listitem [ref=e112]:
            - link [ref=e113]:
              - /url: /brand_products/Kookie Kids
              - generic [ref=e114]: (3)
              - text: Kookie Kids
          - listitem [ref=e115]:
            - link [ref=e116]:
              - /url: /brand_products/Biba
              - generic [ref=e117]: (5)
              - text: Biba
    - generic [ref=e118]:
      - generic [ref=e119]:
        - heading [level=2] [ref=e120]: Features Items
        - generic [ref=e122]:
          - generic [ref=e123]:
            - generic [ref=e124]:
              - img [ref=e125]
              - heading [level=2] [ref=e126]: Rs. 500
              - paragraph [ref=e127]: Blue Top
              - generic [ref=e128] [cursor=pointer]:
                - generic [ref=e129]: 
                - text: Add to cart
            - generic [ref=e130]:
              - heading [level=2] [ref=e131]: Rs. 500
              - paragraph [ref=e132]: Blue Top
              - generic [ref=e133] [cursor=pointer]:
                - generic [ref=e134]: 
                - text: Add to cart
          - list [ref=e136]:
            - listitem [ref=e137]:
              - link [ref=e138]:
                - /url: /product_details/1
                - generic [ref=e139]: 
                - text: View Product
        - generic [ref=e141]:
          - generic [ref=e142]:
            - generic [ref=e143]:
              - img [ref=e144]
              - heading [level=2] [ref=e145]: Rs. 400
              - paragraph [ref=e146]:
                - text: Men
                - link [ref=e147] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e148]
                  - text: Tshirt
                - link [ref=e150] [cursor=pointer]:
                  - img [ref=e152]
                  - text: T-Shirt e-commerce
              - generic [ref=e154] [cursor=pointer]:
                - generic [ref=e155]: 
                - text: Add to cart
            - generic [ref=e156]:
              - heading [level=2] [ref=e157]: Rs. 400
              - paragraph [ref=e158]: Men Tshirt
              - generic [ref=e159] [cursor=pointer]:
                - generic [ref=e160]: 
                - text: Add to cart
          - list [ref=e162]:
            - listitem [ref=e163]:
              - link [ref=e164]:
                - /url: /product_details/2
                - generic [ref=e165]: 
                - text: View Product
        - generic [ref=e167]:
          - generic [ref=e168]:
            - generic [ref=e169]:
              - img [ref=e170]
              - heading [level=2] [ref=e171]: Rs. 1000
              - paragraph [ref=e172]: Sleeveless Dress
              - generic [ref=e173] [cursor=pointer]:
                - generic [ref=e174]: 
                - text: Add to cart
            - generic [ref=e175]:
              - heading [level=2] [ref=e176]: Rs. 1000
              - paragraph [ref=e177]: Sleeveless Dress
              - generic [ref=e178] [cursor=pointer]:
                - generic [ref=e179]: 
                - text: Add to cart
          - list [ref=e181]:
            - listitem [ref=e182]:
              - link [ref=e183]:
                - /url: /product_details/3
                - generic [ref=e184]: 
                - text: View Product
        - generic [ref=e186]:
          - generic [ref=e187]:
            - generic [ref=e188]:
              - img [ref=e189]
              - heading [level=2] [ref=e190]: Rs. 1500
              - paragraph [ref=e191]: Stylish Dress
              - generic [ref=e192] [cursor=pointer]:
                - generic [ref=e193]: 
                - text: Add to cart
            - generic [ref=e194]:
              - heading [level=2] [ref=e195]: Rs. 1500
              - paragraph [ref=e196]: Stylish Dress
              - generic [ref=e197] [cursor=pointer]:
                - generic [ref=e198]: 
                - text: Add to cart
          - list [ref=e200]:
            - listitem [ref=e201]:
              - link [ref=e202]:
                - /url: /product_details/4
                - generic [ref=e203]: 
                - text: View Product
        - generic [ref=e205]:
          - generic [ref=e206]:
            - generic [ref=e207]:
              - img [ref=e208]
              - heading [level=2] [ref=e209]: Rs. 600
              - paragraph [ref=e210]: Winter Top
              - generic [ref=e211] [cursor=pointer]:
                - generic [ref=e212]: 
                - text: Add to cart
            - generic [ref=e213]:
              - heading [level=2] [ref=e214]: Rs. 600
              - paragraph [ref=e215]: Winter Top
              - generic [ref=e216] [cursor=pointer]:
                - generic [ref=e217]: 
                - text: Add to cart
          - list [ref=e219]:
            - listitem [ref=e220]:
              - link [ref=e221]:
                - /url: /product_details/5
                - generic [ref=e222]: 
                - text: View Product
        - generic [ref=e224]:
          - generic [ref=e225]:
            - generic [ref=e226]:
              - img [ref=e227]
              - heading [level=2] [ref=e228]: Rs. 400
              - paragraph [ref=e229]: Summer White Top
              - generic [ref=e230] [cursor=pointer]:
                - generic [ref=e231]: 
                - text: Add to cart
            - generic [ref=e232]:
              - heading [level=2] [ref=e233]: Rs. 400
              - paragraph [ref=e234]: Summer White Top
              - generic [ref=e235] [cursor=pointer]:
                - generic [ref=e236]: 
                - text: Add to cart
          - list [ref=e238]:
            - listitem [ref=e239]:
              - link [ref=e240]:
                - /url: /product_details/6
                - generic [ref=e241]: 
                - text: View Product
        - generic [ref=e243]:
          - generic [ref=e244]:
            - generic [ref=e245]:
              - img [ref=e246]
              - heading [level=2] [ref=e247]: Rs. 1000
              - paragraph [ref=e248]: Madame Top For Women
              - generic [ref=e249] [cursor=pointer]:
                - generic [ref=e250]: 
                - text: Add to cart
            - generic [ref=e251]:
              - heading [level=2] [ref=e252]: Rs. 1000
              - paragraph [ref=e253]: Madame Top For Women
              - generic [ref=e254] [cursor=pointer]:
                - generic [ref=e255]: 
                - text: Add to cart
          - list [ref=e257]:
            - listitem [ref=e258]:
              - link [ref=e259]:
                - /url: /product_details/7
                - generic [ref=e260]: 
                - text: View Product
        - generic [ref=e262]:
          - generic [ref=e263]:
            - generic [ref=e264]:
              - img [ref=e265]
              - heading [level=2] [ref=e266]: Rs. 700
              - paragraph [ref=e267]: Fancy Green Top
              - generic [ref=e268] [cursor=pointer]:
                - generic [ref=e269]: 
                - text: Add to cart
            - generic [ref=e270]:
              - heading [level=2] [ref=e271]: Rs. 700
              - paragraph [ref=e272]: Fancy Green Top
              - generic [ref=e273] [cursor=pointer]:
                - generic [ref=e274]: 
                - text: Add to cart
          - list [ref=e276]:
            - listitem [ref=e277]:
              - link [ref=e278]:
                - /url: /product_details/8
                - generic [ref=e279]: 
                - text: View Product
        - generic [ref=e281]:
          - generic [ref=e282]:
            - generic [ref=e283]:
              - img [ref=e284]
              - heading [level=2] [ref=e285]: Rs. 499
              - paragraph [ref=e286]: Sleeves Printed Top - White
              - generic [ref=e287] [cursor=pointer]:
                - generic [ref=e288]: 
                - text: Add to cart
            - generic [ref=e289]:
              - heading [level=2] [ref=e290]: Rs. 499
              - paragraph [ref=e291]: Sleeves Printed Top - White
              - generic [ref=e292] [cursor=pointer]:
                - generic [ref=e293]: 
                - text: Add to cart
          - list [ref=e295]:
            - listitem [ref=e296]:
              - link [ref=e297]:
                - /url: /product_details/11
                - generic [ref=e298]: 
                - text: View Product
        - generic [ref=e300]:
          - generic [ref=e301]:
            - generic [ref=e302]:
              - img [ref=e303]
              - heading [level=2] [ref=e304]: Rs. 359
              - paragraph [ref=e305]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e306] [cursor=pointer]:
                - generic [ref=e307]: 
                - text: Add to cart
            - generic [ref=e308]:
              - heading [level=2] [ref=e309]: Rs. 359
              - paragraph [ref=e310]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e311] [cursor=pointer]:
                - generic [ref=e312]: 
                - text: Add to cart
          - list [ref=e314]:
            - listitem [ref=e315]:
              - link [ref=e316]:
                - /url: /product_details/12
                - generic [ref=e317]: 
                - text: View Product
        - generic [ref=e319]:
          - generic [ref=e320]:
            - generic [ref=e321]:
              - img [ref=e322]
              - heading [level=2] [ref=e323]: Rs. 278
              - paragraph [ref=e324]: Frozen Tops For Kids
              - generic [ref=e325] [cursor=pointer]:
                - generic [ref=e326]: 
                - text: Add to cart
            - generic [ref=e327]:
              - heading [level=2] [ref=e328]: Rs. 278
              - paragraph [ref=e329]: Frozen Tops For Kids
              - generic [ref=e330] [cursor=pointer]:
                - generic [ref=e331]: 
                - text: Add to cart
          - list [ref=e333]:
            - listitem [ref=e334]:
              - link [ref=e335]:
                - /url: /product_details/13
                - generic [ref=e336]: 
                - text: View Product
        - generic [ref=e338]:
          - generic [ref=e339]:
            - generic [ref=e340]:
              - img [ref=e341]
              - heading [level=2] [ref=e342]: Rs. 679
              - paragraph [ref=e343]: Full Sleeves Top Cherry - Pink
              - generic [ref=e344] [cursor=pointer]:
                - generic [ref=e345]: 
                - text: Add to cart
            - generic [ref=e346]:
              - heading [level=2] [ref=e347]: Rs. 679
              - paragraph [ref=e348]: Full Sleeves Top Cherry - Pink
              - generic [ref=e349] [cursor=pointer]:
                - generic [ref=e350]: 
                - text: Add to cart
          - list [ref=e352]:
            - listitem [ref=e353]:
              - link [ref=e354]:
                - /url: /product_details/14
                - generic [ref=e355]: 
                - text: View Product
        - generic [ref=e357]:
          - generic [ref=e358]:
            - generic [ref=e359]:
              - img [ref=e360]
              - heading [level=2] [ref=e361]: Rs. 315
              - paragraph [ref=e362]: Printed Off Shoulder Top - White
              - generic [ref=e363] [cursor=pointer]:
                - generic [ref=e364]: 
                - text: Add to cart
            - generic [ref=e365]:
              - heading [level=2] [ref=e366]: Rs. 315
              - paragraph [ref=e367]: Printed Off Shoulder Top - White
              - generic [ref=e368] [cursor=pointer]:
                - generic [ref=e369]: 
                - text: Add to cart
          - list [ref=e371]:
            - listitem [ref=e372]:
              - link [ref=e373]:
                - /url: /product_details/15
                - generic [ref=e374]: 
                - text: View Product
        - generic [ref=e376]:
          - generic [ref=e377]:
            - generic [ref=e378]:
              - img [ref=e379]
              - heading [level=2] [ref=e380]: Rs. 478
              - paragraph [ref=e381]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e382] [cursor=pointer]:
                - generic [ref=e383]: 
                - text: Add to cart
            - generic [ref=e384]:
              - heading [level=2] [ref=e385]: Rs. 478
              - paragraph [ref=e386]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e387] [cursor=pointer]:
                - generic [ref=e388]: 
                - text: Add to cart
          - list [ref=e390]:
            - listitem [ref=e391]:
              - link [ref=e392]:
                - /url: /product_details/16
                - generic [ref=e393]: 
                - text: View Product
        - generic [ref=e395]:
          - generic [ref=e396]:
            - generic [ref=e397]:
              - img [ref=e398]
              - heading [level=2] [ref=e399]: Rs. 1200
              - paragraph [ref=e400]:
                - text: Little Girls Mr. Panda Shirt
                - link [ref=e401] [cursor=pointer]:
                  - img [ref=e403]
                  - text: Shirt e-commerce
              - generic [ref=e405] [cursor=pointer]:
                - generic [ref=e406]: 
                - text: Add to cart
            - generic [ref=e407]:
              - heading [level=2] [ref=e408]: Rs. 1200
              - paragraph [ref=e409]: Little Girls Mr. Panda Shirt
              - generic [ref=e410] [cursor=pointer]:
                - generic [ref=e411]: 
                - text: Add to cart
          - list [ref=e413]:
            - listitem [ref=e414]:
              - link [ref=e415]:
                - /url: /product_details/18
                - generic [ref=e416]: 
                - text: View Product
        - generic [ref=e418]:
          - generic [ref=e419]:
            - generic [ref=e420]:
              - img [ref=e421]
              - heading [level=2] [ref=e422]: Rs. 1050
              - paragraph [ref=e423]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e424] [cursor=pointer]:
                - generic [ref=e425]: 
                - text: Add to cart
            - generic [ref=e426]:
              - heading [level=2] [ref=e427]: Rs. 1050
              - paragraph [ref=e428]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e429] [cursor=pointer]:
                - generic [ref=e430]: 
                - text: Add to cart
          - list [ref=e432]:
            - listitem [ref=e433]:
              - link [ref=e434]:
                - /url: /product_details/19
                - generic [ref=e435]: 
                - text: View Product
        - generic [ref=e437]:
          - generic [ref=e438]:
            - generic [ref=e439]:
              - img [ref=e440]
              - heading [level=2] [ref=e441]: Rs. 1190
              - paragraph [ref=e442]: Cotton Mull Embroidered Dress
              - generic [ref=e443] [cursor=pointer]:
                - generic [ref=e444]: 
                - text: Add to cart
            - generic [ref=e445]:
              - heading [level=2] [ref=e446]: Rs. 1190
              - paragraph [ref=e447]: Cotton Mull Embroidered Dress
              - generic [ref=e448] [cursor=pointer]:
                - generic [ref=e449]: 
                - text: Add to cart
          - list [ref=e451]:
            - listitem [ref=e452]:
              - link [ref=e453]:
                - /url: /product_details/20
                - generic [ref=e454]: 
                - text: View Product
        - generic [ref=e456]:
          - generic [ref=e457]:
            - generic [ref=e458]:
              - img [ref=e459]
              - heading [level=2] [ref=e460]: Rs. 1530
              - paragraph [ref=e461]: Blue Cotton Indie Mickey Dress
              - generic [ref=e462] [cursor=pointer]:
                - generic [ref=e463]: 
                - text: Add to cart
            - generic [ref=e464]:
              - heading [level=2] [ref=e465]: Rs. 1530
              - paragraph [ref=e466]: Blue Cotton Indie Mickey Dress
              - generic [ref=e467] [cursor=pointer]:
                - generic [ref=e468]: 
                - text: Add to cart
          - list [ref=e470]:
            - listitem [ref=e471]:
              - link [ref=e472]:
                - /url: /product_details/21
                - generic [ref=e473]: 
                - text: View Product
        - generic [ref=e475]:
          - generic [ref=e476]:
            - generic [ref=e477]:
              - img [ref=e478]
              - heading [level=2] [ref=e479]: Rs. 1600
              - paragraph [ref=e480]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e481] [cursor=pointer]:
                - generic [ref=e482]: 
                - text: Add to cart
            - generic [ref=e483]:
              - heading [level=2] [ref=e484]: Rs. 1600
              - paragraph [ref=e485]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e486] [cursor=pointer]:
                - generic [ref=e487]: 
                - text: Add to cart
          - list [ref=e489]:
            - listitem [ref=e490]:
              - link [ref=e491]:
                - /url: /product_details/22
                - generic [ref=e492]: 
                - text: View Product
        - generic [ref=e494]:
          - generic [ref=e495]:
            - generic [ref=e496]:
              - img [ref=e497]
              - heading [level=2] [ref=e498]: Rs. 1100
              - paragraph [ref=e499]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e500] [cursor=pointer]:
                - generic [ref=e501]: 
                - text: Add to cart
            - generic [ref=e502]:
              - heading [level=2] [ref=e503]: Rs. 1100
              - paragraph [ref=e504]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e505] [cursor=pointer]:
                - generic [ref=e506]: 
                - text: Add to cart
          - list [ref=e508]:
            - listitem [ref=e509]:
              - link [ref=e510]:
                - /url: /product_details/23
                - generic [ref=e511]: 
                - text: View Product
        - generic [ref=e513]:
          - generic [ref=e514]:
            - generic [ref=e515]:
              - img [ref=e516]
              - heading [level=2] [ref=e517]: Rs. 849
              - paragraph [ref=e518]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e519] [cursor=pointer]:
                - generic [ref=e520]: 
                - text: Add to cart
            - generic [ref=e521]:
              - heading [level=2] [ref=e522]: Rs. 849
              - paragraph [ref=e523]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e524] [cursor=pointer]:
                - generic [ref=e525]: 
                - text: Add to cart
          - list [ref=e527]:
            - listitem [ref=e528]:
              - link [ref=e529]:
                - /url: /product_details/24
                - generic [ref=e530]: 
                - text: View Product
        - generic [ref=e532]:
          - generic [ref=e533]:
            - generic [ref=e534]:
              - img [ref=e535]
              - heading [level=2] [ref=e536]: Rs. 1299
              - paragraph [ref=e537]:
                - text: Pure Cotton V-Neck
                - link [ref=e538] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e539]
                  - text: T-Shirt
                - link [ref=e541] [cursor=pointer]:
                  - img [ref=e543]
                  - text: T-Shirt e-commerce
              - generic [ref=e545] [cursor=pointer]:
                - generic [ref=e546]: 
                - text: Add to cart
            - generic [ref=e547]:
              - heading [level=2] [ref=e548]: Rs. 1299
              - paragraph [ref=e549]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e550] [cursor=pointer]:
                - generic [ref=e551]: 
                - text: Add to cart
          - list [ref=e553]:
            - listitem [ref=e554]:
              - link [ref=e555]:
                - /url: /product_details/28
                - generic [ref=e556]: 
                - text: View Product
        - generic [ref=e558]:
          - generic [ref=e559]:
            - generic [ref=e560]:
              - img [ref=e561]
              - heading [level=2] [ref=e562]: Rs. 1000
              - paragraph [ref=e563]: Green Side Placket Detail T-Shirt
              - generic [ref=e564] [cursor=pointer]:
                - generic [ref=e565]: 
                - text: Add to cart
            - generic [ref=e566]:
              - heading [level=2] [ref=e567]: Rs. 1000
              - paragraph [ref=e568]: Green Side Placket Detail T-Shirt
              - generic [ref=e569] [cursor=pointer]:
                - generic [ref=e570]: 
                - text: Add to cart
          - list [ref=e572]:
            - listitem [ref=e573]:
              - link [ref=e574]:
                - /url: /product_details/29
                - generic [ref=e575]: 
                - text: View Product
        - generic [ref=e577]:
          - generic [ref=e578]:
            - generic [ref=e579]:
              - img [ref=e580]
              - heading [level=2] [ref=e581]: Rs. 1500
              - paragraph [ref=e582]:
                - text: Premium Polo
                - link [ref=e583] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e584]
                  - text: T-Shirts
              - generic [ref=e586] [cursor=pointer]:
                - generic [ref=e587]: 
                - text: Add to cart
            - generic [ref=e588]:
              - heading [level=2] [ref=e589]: Rs. 1500
              - paragraph [ref=e590]: Premium Polo T-Shirts
              - generic [ref=e591] [cursor=pointer]:
                - generic [ref=e592]: 
                - text: Add to cart
          - list [ref=e594]:
            - listitem [ref=e595]:
              - link [ref=e596]:
                - /url: /product_details/30
                - generic [ref=e597]: 
                - text: View Product
        - generic [ref=e599]:
          - generic [ref=e600]:
            - generic [ref=e601]:
              - img [ref=e602]
              - heading [level=2] [ref=e603]: Rs. 850
              - paragraph [ref=e604]: Pure Cotton Neon Green Tshirt
              - generic [ref=e605] [cursor=pointer]:
                - generic [ref=e606]: 
                - text: Add to cart
            - generic [ref=e607]:
              - heading [level=2] [ref=e608]: Rs. 850
              - paragraph [ref=e609]: Pure Cotton Neon Green Tshirt
              - generic [ref=e610] [cursor=pointer]:
                - generic [ref=e611]: 
                - text: Add to cart
          - list [ref=e613]:
            - listitem [ref=e614]:
              - link [ref=e615]:
                - /url: /product_details/31
                - generic [ref=e616]: 
                - text: View Product
        - generic [ref=e618]:
          - generic [ref=e619]:
            - generic [ref=e620]:
              - img [ref=e621]
              - heading [level=2] [ref=e622]: Rs. 799
              - paragraph [ref=e623]: Soft Stretch Jeans
              - generic [ref=e624] [cursor=pointer]:
                - generic [ref=e625]: 
                - text: Add to cart
            - generic [ref=e626]:
              - heading [level=2] [ref=e627]: Rs. 799
              - paragraph [ref=e628]: Soft Stretch Jeans
              - generic [ref=e629] [cursor=pointer]:
                - generic [ref=e630]: 
                - text: Add to cart
          - list [ref=e632]:
            - listitem [ref=e633]:
              - link [ref=e634]:
                - /url: /product_details/33
                - generic [ref=e635]: 
                - text: View Product
        - generic [ref=e637]:
          - generic [ref=e638]:
            - generic [ref=e639]:
              - img [ref=e640]
              - heading [level=2] [ref=e641]: Rs. 1200
              - paragraph [ref=e642]: Regular Fit Straight Jeans
              - generic [ref=e643] [cursor=pointer]:
                - generic [ref=e644]: 
                - text: Add to cart
            - generic [ref=e645]:
              - heading [level=2] [ref=e646]: Rs. 1200
              - paragraph [ref=e647]: Regular Fit Straight Jeans
              - generic [ref=e648] [cursor=pointer]:
                - generic [ref=e649]: 
                - text: Add to cart
          - list [ref=e651]:
            - listitem [ref=e652]:
              - link [ref=e653]:
                - /url: /product_details/35
                - generic [ref=e654]: 
                - text: View Product
        - generic [ref=e656]:
          - generic [ref=e657]:
            - generic [ref=e658]:
              - img [ref=e659]
              - heading [level=2] [ref=e660]: Rs. 1400
              - paragraph [ref=e661]: Grunt Blue Slim Fit Jeans
              - generic [ref=e662] [cursor=pointer]:
                - generic [ref=e663]: 
                - text: Add to cart
            - generic [ref=e664]:
              - heading [level=2] [ref=e665]: Rs. 1400
              - paragraph [ref=e666]: Grunt Blue Slim Fit Jeans
              - generic [ref=e667] [cursor=pointer]:
                - generic [ref=e668]: 
                - text: Add to cart
          - list [ref=e670]:
            - listitem [ref=e671]:
              - link [ref=e672]:
                - /url: /product_details/37
                - generic [ref=e673]: 
                - text: View Product
        - generic [ref=e675]:
          - generic [ref=e676]:
            - generic [ref=e677]:
              - img [ref=e678]
              - heading [level=2] [ref=e679]: Rs. 2300
              - paragraph [ref=e680]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e681] [cursor=pointer]:
                - generic [ref=e682]: 
                - text: Add to cart
            - generic [ref=e683]:
              - heading [level=2] [ref=e684]: Rs. 2300
              - paragraph [ref=e685]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e686] [cursor=pointer]:
                - generic [ref=e687]: 
                - text: Add to cart
          - list [ref=e689]:
            - listitem [ref=e690]:
              - link [ref=e691]:
                - /url: /product_details/38
                - generic [ref=e692]: 
                - text: View Product
        - generic [ref=e694]:
          - generic [ref=e695]:
            - generic [ref=e696]:
              - img [ref=e697]
              - heading [level=2] [ref=e698]: Rs. 3000
              - paragraph [ref=e699]: Cotton Silk Hand Block Print Saree
              - generic [ref=e700] [cursor=pointer]:
                - generic [ref=e701]: 
                - text: Add to cart
            - generic [ref=e702]:
              - heading [level=2] [ref=e703]: Rs. 3000
              - paragraph [ref=e704]: Cotton Silk Hand Block Print Saree
              - generic [ref=e705] [cursor=pointer]:
                - generic [ref=e706]: 
                - text: Add to cart
          - list [ref=e708]:
            - listitem [ref=e709]:
              - link [ref=e710]:
                - /url: /product_details/39
                - generic [ref=e711]: 
                - text: View Product
        - generic [ref=e713]:
          - generic [ref=e714]:
            - generic [ref=e715]:
              - img [ref=e716]
              - heading [level=2] [ref=e717]: Rs. 3500
              - paragraph [ref=e718]: Rust Red Linen Saree
              - generic [ref=e719] [cursor=pointer]:
                - generic [ref=e720]: 
                - text: Add to cart
            - generic [ref=e721]:
              - heading [level=2] [ref=e722]: Rs. 3500
              - paragraph [ref=e723]: Rust Red Linen Saree
              - generic [ref=e724] [cursor=pointer]:
                - generic [ref=e725]: 
                - text: Add to cart
          - list [ref=e727]:
            - listitem [ref=e728]:
              - link [ref=e729]:
                - /url: /product_details/40
                - generic [ref=e730]: 
                - text: View Product
        - generic [ref=e732]:
          - generic [ref=e733]:
            - generic [ref=e734]:
              - img [ref=e735]
              - heading [level=2] [ref=e736]: Rs. 5000
              - paragraph [ref=e737]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e738] [cursor=pointer]:
                - generic [ref=e739]: 
                - text: Add to cart
            - generic [ref=e740]:
              - heading [level=2] [ref=e741]: Rs. 5000
              - paragraph [ref=e742]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e743] [cursor=pointer]:
                - generic [ref=e744]: 
                - text: Add to cart
          - list [ref=e746]:
            - listitem [ref=e747]:
              - link [ref=e748]:
                - /url: /product_details/41
                - generic [ref=e749]: 
                - text: View Product
        - generic [ref=e751]:
          - generic [ref=e752]:
            - generic [ref=e753]:
              - img [ref=e754]
              - heading [level=2] [ref=e755]: Rs. 1400
              - paragraph [ref=e756]: Lace Top For Women
              - generic [ref=e757] [cursor=pointer]:
                - generic [ref=e758]: 
                - text: Add to cart
            - generic [ref=e759]:
              - heading [level=2] [ref=e760]: Rs. 1400
              - paragraph [ref=e761]: Lace Top For Women
              - generic [ref=e762] [cursor=pointer]:
                - generic [ref=e763]: 
                - text: Add to cart
          - list [ref=e765]:
            - listitem [ref=e766]:
              - link [ref=e767]:
                - /url: /product_details/42
                - generic [ref=e768]: 
                - text: View Product
        - generic [ref=e770]:
          - generic [ref=e771]:
            - generic [ref=e772]:
              - img [ref=e773]
              - heading [level=2] [ref=e774]: Rs. 1389
              - paragraph [ref=e775]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e776] [cursor=pointer]:
                - generic [ref=e777]: 
                - text: Add to cart
            - generic [ref=e778]:
              - heading [level=2] [ref=e779]: Rs. 1389
              - paragraph [ref=e780]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e781] [cursor=pointer]:
                - generic [ref=e782]: 
                - text: Add to cart
          - list [ref=e784]:
            - listitem [ref=e785]:
              - link [ref=e786]:
                - /url: /product_details/43
                - generic [ref=e787]: 
                - text: View Product
      - generic [ref=e788]:
        - heading [level=2] [ref=e789]: recommended items
        - generic [ref=e790]:
          - generic [ref=e791]:
            - generic [ref=e795]:
              - img [ref=e796]
              - heading [level=2] [ref=e797]: Rs. 500
              - paragraph [ref=e798]: Blue Top
              - generic [ref=e799] [cursor=pointer]:
                - generic [ref=e800]: 
                - text: Add to cart
            - generic [ref=e804]:
              - img [ref=e805]
              - heading [level=2] [ref=e806]: Rs. 400
              - paragraph [ref=e807]: Men Tshirt
              - generic [ref=e808] [cursor=pointer]:
                - generic [ref=e809]: 
                - text: Add to cart
            - generic [ref=e813]:
              - img [ref=e814]
              - heading [level=2] [ref=e815]: Rs. 1000
              - paragraph [ref=e816]: Rs. 1000
              - generic [ref=e817] [cursor=pointer]:
                - generic [ref=e818]: 
                - text: Add to cart
            - text:   
          - link [ref=e819]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e820]: 
          - link [ref=e821]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e822]: 
  - insertion [ref=e824]
  - contentinfo [ref=e826]:
    - generic [ref=e831]:
      - heading [level=2] [ref=e832]: Subscription
      - generic [ref=e833]:
        - textbox [ref=e834]:
          - /placeholder: Your email address
        - button [ref=e835] [cursor=pointer]:
          - generic [ref=e836]: 
        - paragraph [ref=e837]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e841]: Copyright © 2021 All rights reserved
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
> 17 |     await expect(page).toHaveTitle('Automation Exercise - All Products');
     |                        ^ Error: expect(page).toHaveTitle(expected) failed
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
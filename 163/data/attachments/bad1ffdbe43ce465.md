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
          - generic [active] [ref=f7e1]:
            - generic [ref=f7e9]:
              - link [ref=f7e10] [cursor=pointer]:
                - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CPR4aGsEja5fcO_OF7L4P5MTq4Amn0PWiiwGC8c7iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QWAf5-SEi0qjCAKgBs07E40wAVk77vCfJaUpuEWPulORFoB0P50S1zV16nUNHtBkLd14s9gjjWOVXEBcWQ2Lw71_yQfHgKksFhxBtQLLzexvGLWS48BYO-0jSeKRHK2LJLghDwL72qJQsSOhvtwb-PQYE5TE_GlHy93sAhSipD9EQtHRE-zC4gUoc1Gp3KjFrUIZzoaP3QuMTEJ2OwC2-FM57q7n5oy9aqjHWEI9IfiBGimKJtMxbzQ2HUJ5EQgGVnfH8f3LK1jg6edP7uKW61Hwe7ibelnVYJn4vLUy9td1mlq6m3wzzAFQlEva1kbqFzta83YdWGtBKTsnIeQcj08AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpY7Ii3iqXamANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjt07eKpdqYAxXzAtsBHWSiGpyIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIl9G3iqXamAMV8wLbAR1kohqcEAEYASAAEgLNivD_BwE&num=1&cid=CAQSmwIAogo4dfTwRPXRqzCDDmb_0CcYuMX_U6p92F5_TReJIFsrgE2y5nZjUdz-Hz0Dr7Wmded0Zf5copFdORenrsoOEkInjeuLxmcmZvIxedgjaDFnx_wLv7j13_OW0B30q7NBlbq1RcUS_XUjp9cL_LhXBVw_gM1TyIUyWCxWHcrkrS2eXCiDVlsLSEEAQCzMPQFqOVq-OdcqlSmPrlO9eQjALcNfnoU2a0zJGq7LGDzuBYfPvG_FbidV81DW1NrUoNlGTBfXajHm4A7OLwWfCujKcwA6crsQB_stzLSQl3RbKELO0oUn1UbLgC8571ad7cHRADb-oE1QFHEdMtGFpZsbQwHFffIWoGAqFWDnnm9WZrT5jYpKyM7jZhTrGAE&sig=AOD64_0uSScZWjYizs3w6of-tVJIWeiZ4Q&rf=1&nb=19&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
                - img [ref=f7e11]
              - generic "Google Chrome" [ref=f7e12]:
                - link "Download Google Chrome" [ref=f7e13] [cursor=pointer]:
                  - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CPR4aGsEja5fcO_OF7L4P5MTq4Amn0PWiiwGC8c7iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QWAf5-SEi0qjCAKgBs07E40wAVk77vCfJaUpuEWPulORFoB0P50S1zV16nUNHtBkLd14s9gjjWOVXEBcWQ2Lw71_yQfHgKksFhxBtQLLzexvGLWS48BYO-0jSeKRHK2LJLghDwL72qJQsSOhvtwb-PQYE5TE_GlHy93sAhSipD9EQtHRE-zC4gUoc1Gp3KjFrUIZzoaP3QuMTEJ2OwC2-FM57q7n5oy9aqjHWEI9IfiBGimKJtMxbzQ2HUJ5EQgGVnfH8f3LK1jg6edP7uKW61Hwe7ibelnVYJn4vLUy9td1mlq6m3wzzAFQlEva1kbqFzta83YdWGtBKTsnIeQcj08AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpY7Ii3iqXamANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjt07eKpdqYAxXzAtsBHWSiGpyIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIl9G3iqXamAMV8wLbAR1kohqcEAEYASAAEgLNivD_BwE&num=1&cid=CAQSmwIAogo4dfTwRPXRqzCDDmb_0CcYuMX_U6p92F5_TReJIFsrgE2y5nZjUdz-Hz0Dr7Wmded0Zf5copFdORenrsoOEkInjeuLxmcmZvIxedgjaDFnx_wLv7j13_OW0B30q7NBlbq1RcUS_XUjp9cL_LhXBVw_gM1TyIUyWCxWHcrkrS2eXCiDVlsLSEEAQCzMPQFqOVq-OdcqlSmPrlO9eQjALcNfnoU2a0zJGq7LGDzuBYfPvG_FbidV81DW1NrUoNlGTBfXajHm4A7OLwWfCujKcwA6crsQB_stzLSQl3RbKELO0oUn1UbLgC8571ad7cHRADb-oE1QFHEdMtGFpZsbQwHFffIWoGAqFWDnnm9WZrT5jYpKyM7jZhTrGAE&sig=AOD64_0uSScZWjYizs3w6of-tVJIWeiZ4Q&rf=1&nb=0&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
              - link "Chrome is fast for everything you do online. Download for your computer." [ref=f7e15] [cursor=pointer]:
                - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CPR4aGsEja5fcO_OF7L4P5MTq4Amn0PWiiwGC8c7iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QWAf5-SEi0qjCAKgBs07E40wAVk77vCfJaUpuEWPulORFoB0P50S1zV16nUNHtBkLd14s9gjjWOVXEBcWQ2Lw71_yQfHgKksFhxBtQLLzexvGLWS48BYO-0jSeKRHK2LJLghDwL72qJQsSOhvtwb-PQYE5TE_GlHy93sAhSipD9EQtHRE-zC4gUoc1Gp3KjFrUIZzoaP3QuMTEJ2OwC2-FM57q7n5oy9aqjHWEI9IfiBGimKJtMxbzQ2HUJ5EQgGVnfH8f3LK1jg6edP7uKW61Hwe7ibelnVYJn4vLUy9td1mlq6m3wzzAFQlEva1kbqFzta83YdWGtBKTsnIeQcj08AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpY7Ii3iqXamANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjt07eKpdqYAxXzAtsBHWSiGpyIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIl9G3iqXamAMV8wLbAR1kohqcEAEYASAAEgLNivD_BwE&num=1&cid=CAQSmwIAogo4dfTwRPXRqzCDDmb_0CcYuMX_U6p92F5_TReJIFsrgE2y5nZjUdz-Hz0Dr7Wmded0Zf5copFdORenrsoOEkInjeuLxmcmZvIxedgjaDFnx_wLv7j13_OW0B30q7NBlbq1RcUS_XUjp9cL_LhXBVw_gM1TyIUyWCxWHcrkrS2eXCiDVlsLSEEAQCzMPQFqOVq-OdcqlSmPrlO9eQjALcNfnoU2a0zJGq7LGDzuBYfPvG_FbidV81DW1NrUoNlGTBfXajHm4A7OLwWfCujKcwA6crsQB_stzLSQl3RbKELO0oUn1UbLgC8571ad7cHRADb-oE1QFHEdMtGFpZsbQwHFffIWoGAqFWDnnm9WZrT5jYpKyM7jZhTrGAE&sig=AOD64_0uSScZWjYizs3w6of-tVJIWeiZ4Q&rf=1&nb=7&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
                - generic [ref=f7e16]:
                  - text: Chrome is fast for everything
                  - text: you do online. Download for
                  - text: your computer.
              - link "Download" [ref=f7e17] [cursor=pointer]:
                - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CPR4aGsEja5fcO_OF7L4P5MTq4Amn0PWiiwGC8c7iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QWAf5-SEi0qjCAKgBs07E40wAVk77vCfJaUpuEWPulORFoB0P50S1zV16nUNHtBkLd14s9gjjWOVXEBcWQ2Lw71_yQfHgKksFhxBtQLLzexvGLWS48BYO-0jSeKRHK2LJLghDwL72qJQsSOhvtwb-PQYE5TE_GlHy93sAhSipD9EQtHRE-zC4gUoc1Gp3KjFrUIZzoaP3QuMTEJ2OwC2-FM57q7n5oy9aqjHWEI9IfiBGimKJtMxbzQ2HUJ5EQgGVnfH8f3LK1jg6edP7uKW61Hwe7ibelnVYJn4vLUy9td1mlq6m3wzzAFQlEva1kbqFzta83YdWGtBKTsnIeQcj08AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpY7Ii3iqXamANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjt07eKpdqYAxXzAtsBHWSiGpyIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIl9G3iqXamAMV8wLbAR1kohqcEAEYASAAEgLNivD_BwE&num=1&cid=CAQSmwIAogo4dfTwRPXRqzCDDmb_0CcYuMX_U6p92F5_TReJIFsrgE2y5nZjUdz-Hz0Dr7Wmded0Zf5copFdORenrsoOEkInjeuLxmcmZvIxedgjaDFnx_wLv7j13_OW0B30q7NBlbq1RcUS_XUjp9cL_LhXBVw_gM1TyIUyWCxWHcrkrS2eXCiDVlsLSEEAQCzMPQFqOVq-OdcqlSmPrlO9eQjALcNfnoU2a0zJGq7LGDzuBYfPvG_FbidV81DW1NrUoNlGTBfXajHm4A7OLwWfCujKcwA6crsQB_stzLSQl3RbKELO0oUn1UbLgC8571ad7cHRADb-oE1QFHEdMtGFpZsbQwHFffIWoGAqFWDnnm9WZrT5jYpKyM7jZhTrGAE&sig=AOD64_0uSScZWjYizs3w6of-tVJIWeiZ4Q&rf=1&nb=8&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
                - generic [ref=f7e18]: Download
            - img [ref=f7e22] [cursor=pointer]
            - button [ref=f7e26] [cursor=pointer]:
              - img [ref=f7e27]
            - iframe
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
                  - text: T-Shirt E-commerce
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
              - paragraph [ref=e191]:
                - text: Stylish Dress
                - link [ref=e192] [cursor=pointer]:
                  - img [ref=e194]
                  - text: Dress E-commerce
              - generic [ref=e196] [cursor=pointer]:
                - generic [ref=e197]: 
                - text: Add to cart
            - generic [ref=e198]:
              - heading [level=2] [ref=e199]: Rs. 1500
              - paragraph [ref=e200]: Stylish Dress
              - generic [ref=e201] [cursor=pointer]:
                - generic [ref=e202]: 
                - text: Add to cart
          - list [ref=e204]:
            - listitem [ref=e205]:
              - link [ref=e206]:
                - /url: /product_details/4
                - generic [ref=e207]: 
                - text: View Product
        - generic [ref=e209]:
          - generic [ref=e210]:
            - generic [ref=e211]:
              - img [ref=e212]
              - heading [level=2] [ref=e213]: Rs. 600
              - paragraph [ref=e214]: Winter Top
              - generic [ref=e215] [cursor=pointer]:
                - generic [ref=e216]: 
                - text: Add to cart
            - generic [ref=e217]:
              - heading [level=2] [ref=e218]: Rs. 600
              - paragraph [ref=e219]: Winter Top
              - generic [ref=e220] [cursor=pointer]:
                - generic [ref=e221]: 
                - text: Add to cart
          - list [ref=e223]:
            - listitem [ref=e224]:
              - link [ref=e225]:
                - /url: /product_details/5
                - generic [ref=e226]: 
                - text: View Product
        - generic [ref=e228]:
          - generic [ref=e229]:
            - generic [ref=e230]:
              - img [ref=e231]
              - heading [level=2] [ref=e232]: Rs. 400
              - paragraph [ref=e233]: Summer White Top
              - generic [ref=e234] [cursor=pointer]:
                - generic [ref=e235]: 
                - text: Add to cart
            - generic [ref=e236]:
              - heading [level=2] [ref=e237]: Rs. 400
              - paragraph [ref=e238]: Summer White Top
              - generic [ref=e239] [cursor=pointer]:
                - generic [ref=e240]: 
                - text: Add to cart
          - list [ref=e242]:
            - listitem [ref=e243]:
              - link [ref=e244]:
                - /url: /product_details/6
                - generic [ref=e245]: 
                - text: View Product
        - generic [ref=e247]:
          - generic [ref=e248]:
            - generic [ref=e249]:
              - img [ref=e250]
              - heading [level=2] [ref=e251]: Rs. 1000
              - paragraph [ref=e252]: Madame Top For Women
              - generic [ref=e253] [cursor=pointer]:
                - generic [ref=e254]: 
                - text: Add to cart
            - generic [ref=e255]:
              - heading [level=2] [ref=e256]: Rs. 1000
              - paragraph [ref=e257]: Madame Top For Women
              - generic [ref=e258] [cursor=pointer]:
                - generic [ref=e259]: 
                - text: Add to cart
          - list [ref=e261]:
            - listitem [ref=e262]:
              - link [ref=e263]:
                - /url: /product_details/7
                - generic [ref=e264]: 
                - text: View Product
        - generic [ref=e266]:
          - generic [ref=e267]:
            - generic [ref=e268]:
              - img [ref=e269]
              - heading [level=2] [ref=e270]: Rs. 700
              - paragraph [ref=e271]: Fancy Green Top
              - generic [ref=e272] [cursor=pointer]:
                - generic [ref=e273]: 
                - text: Add to cart
            - generic [ref=e274]:
              - heading [level=2] [ref=e275]: Rs. 700
              - paragraph [ref=e276]: Fancy Green Top
              - generic [ref=e277] [cursor=pointer]:
                - generic [ref=e278]: 
                - text: Add to cart
          - list [ref=e280]:
            - listitem [ref=e281]:
              - link [ref=e282]:
                - /url: /product_details/8
                - generic [ref=e283]: 
                - text: View Product
        - generic [ref=e285]:
          - generic [ref=e286]:
            - generic [ref=e287]:
              - img [ref=e288]
              - heading [level=2] [ref=e289]: Rs. 499
              - paragraph [ref=e290]: Sleeves Printed Top - White
              - generic [ref=e291] [cursor=pointer]:
                - generic [ref=e292]: 
                - text: Add to cart
            - generic [ref=e293]:
              - heading [level=2] [ref=e294]: Rs. 499
              - paragraph [ref=e295]: Sleeves Printed Top - White
              - generic [ref=e296] [cursor=pointer]:
                - generic [ref=e297]: 
                - text: Add to cart
          - list [ref=e299]:
            - listitem [ref=e300]:
              - link [ref=e301]:
                - /url: /product_details/11
                - generic [ref=e302]: 
                - text: View Product
        - generic [ref=e304]:
          - generic [ref=e305]:
            - generic [ref=e306]:
              - img [ref=e307]
              - heading [level=2] [ref=e308]: Rs. 359
              - paragraph [ref=e309]:
                - text: Half Sleeves Top Schiffli Detailing - Pink
                - link [ref=e310] [cursor=pointer]:
                  - img [ref=e312]
                  - text: Sleeved Tops
              - generic [ref=e314] [cursor=pointer]:
                - generic [ref=e315]: 
                - text: Add to cart
            - generic [ref=e316]:
              - heading [level=2] [ref=e317]: Rs. 359
              - paragraph [ref=e318]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e319] [cursor=pointer]:
                - generic [ref=e320]: 
                - text: Add to cart
          - list [ref=e322]:
            - listitem [ref=e323]:
              - link [ref=e324]:
                - /url: /product_details/12
                - generic [ref=e325]: 
                - text: View Product
        - generic [ref=e327]:
          - generic [ref=e328]:
            - generic [ref=e329]:
              - img [ref=e330]
              - heading [level=2] [ref=e331]: Rs. 278
              - paragraph [ref=e332]: Frozen Tops For Kids
              - generic [ref=e333] [cursor=pointer]:
                - generic [ref=e334]: 
                - text: Add to cart
            - generic [ref=e335]:
              - heading [level=2] [ref=e336]: Rs. 278
              - paragraph [ref=e337]: Frozen Tops For Kids
              - generic [ref=e338] [cursor=pointer]:
                - generic [ref=e339]: 
                - text: Add to cart
          - list [ref=e341]:
            - listitem [ref=e342]:
              - link [ref=e343]:
                - /url: /product_details/13
                - generic [ref=e344]: 
                - text: View Product
        - generic [ref=e346]:
          - generic [ref=e347]:
            - generic [ref=e348]:
              - img [ref=e349]
              - heading [level=2] [ref=e350]: Rs. 679
              - paragraph [ref=e351]: Full Sleeves Top Cherry - Pink
              - generic [ref=e352] [cursor=pointer]:
                - generic [ref=e353]: 
                - text: Add to cart
            - generic [ref=e354]:
              - heading [level=2] [ref=e355]: Rs. 679
              - paragraph [ref=e356]: Full Sleeves Top Cherry - Pink
              - generic [ref=e357] [cursor=pointer]:
                - generic [ref=e358]: 
                - text: Add to cart
          - list [ref=e360]:
            - listitem [ref=e361]:
              - link [ref=e362]:
                - /url: /product_details/14
                - generic [ref=e363]: 
                - text: View Product
        - generic [ref=e365]:
          - generic [ref=e366]:
            - generic [ref=e367]:
              - img [ref=e368]
              - heading [level=2] [ref=e369]: Rs. 315
              - paragraph [ref=e370]: Printed Off Shoulder Top - White
              - generic [ref=e371] [cursor=pointer]:
                - generic [ref=e372]: 
                - text: Add to cart
            - generic [ref=e373]:
              - heading [level=2] [ref=e374]: Rs. 315
              - paragraph [ref=e375]: Printed Off Shoulder Top - White
              - generic [ref=e376] [cursor=pointer]:
                - generic [ref=e377]: 
                - text: Add to cart
          - list [ref=e379]:
            - listitem [ref=e380]:
              - link [ref=e381]:
                - /url: /product_details/15
                - generic [ref=e382]: 
                - text: View Product
        - generic [ref=e384]:
          - generic [ref=e385]:
            - generic [ref=e386]:
              - img [ref=e387]
              - heading [level=2] [ref=e388]: Rs. 478
              - paragraph [ref=e389]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e390] [cursor=pointer]:
                - generic [ref=e391]: 
                - text: Add to cart
            - generic [ref=e392]:
              - heading [level=2] [ref=e393]: Rs. 478
              - paragraph [ref=e394]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e395] [cursor=pointer]:
                - generic [ref=e396]: 
                - text: Add to cart
          - list [ref=e398]:
            - listitem [ref=e399]:
              - link [ref=e400]:
                - /url: /product_details/16
                - generic [ref=e401]: 
                - text: View Product
        - generic [ref=e403]:
          - generic [ref=e404]:
            - generic [ref=e405]:
              - img [ref=e406]
              - heading [level=2] [ref=e407]: Rs. 1200
              - paragraph [ref=e408]: Little Girls Mr. Panda Shirt
              - generic [ref=e409] [cursor=pointer]:
                - generic [ref=e410]: 
                - text: Add to cart
            - generic [ref=e411]:
              - heading [level=2] [ref=e412]: Rs. 1200
              - paragraph [ref=e413]: Little Girls Mr. Panda Shirt
              - generic [ref=e414] [cursor=pointer]:
                - generic [ref=e415]: 
                - text: Add to cart
          - list [ref=e417]:
            - listitem [ref=e418]:
              - link [ref=e419]:
                - /url: /product_details/18
                - generic [ref=e420]: 
                - text: View Product
        - generic [ref=e422]:
          - generic [ref=e423]:
            - generic [ref=e424]:
              - img [ref=e425]
              - heading [level=2] [ref=e426]: Rs. 1050
              - paragraph [ref=e427]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e428] [cursor=pointer]:
                - generic [ref=e429]: 
                - text: Add to cart
            - generic [ref=e430]:
              - heading [level=2] [ref=e431]: Rs. 1050
              - paragraph [ref=e432]: Sleeveless Unicorn Patch Gown - Pink
              - generic [ref=e433] [cursor=pointer]:
                - generic [ref=e434]: 
                - text: Add to cart
          - list [ref=e436]:
            - listitem [ref=e437]:
              - link [ref=e438]:
                - /url: /product_details/19
                - generic [ref=e439]: 
                - text: View Product
        - generic [ref=e441]:
          - generic [ref=e442]:
            - generic [ref=e443]:
              - img [ref=e444]
              - heading [level=2] [ref=e445]: Rs. 1190
              - paragraph [ref=e446]: Cotton Mull Embroidered Dress
              - generic [ref=e447] [cursor=pointer]:
                - generic [ref=e448]: 
                - text: Add to cart
            - generic [ref=e449]:
              - heading [level=2] [ref=e450]: Rs. 1190
              - paragraph [ref=e451]: Cotton Mull Embroidered Dress
              - generic [ref=e452] [cursor=pointer]:
                - generic [ref=e453]: 
                - text: Add to cart
          - list [ref=e455]:
            - listitem [ref=e456]:
              - link [ref=e457]:
                - /url: /product_details/20
                - generic [ref=e458]: 
                - text: View Product
        - generic [ref=e460]:
          - generic [ref=e461]:
            - generic [ref=e462]:
              - img [ref=e463]
              - heading [level=2] [ref=e464]: Rs. 1530
              - paragraph [ref=e465]: Blue Cotton Indie Mickey Dress
              - generic [ref=e466] [cursor=pointer]:
                - generic [ref=e467]: 
                - text: Add to cart
            - generic [ref=e468]:
              - heading [level=2] [ref=e469]: Rs. 1530
              - paragraph [ref=e470]: Blue Cotton Indie Mickey Dress
              - generic [ref=e471] [cursor=pointer]:
                - generic [ref=e472]: 
                - text: Add to cart
          - list [ref=e474]:
            - listitem [ref=e475]:
              - link [ref=e476]:
                - /url: /product_details/21
                - generic [ref=e477]: 
                - text: View Product
        - generic [ref=e479]:
          - generic [ref=e480]:
            - generic [ref=e481]:
              - img [ref=e482]
              - heading [level=2] [ref=e483]: Rs. 1600
              - paragraph [ref=e484]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e485] [cursor=pointer]:
                - generic [ref=e486]: 
                - text: Add to cart
            - generic [ref=e487]:
              - heading [level=2] [ref=e488]: Rs. 1600
              - paragraph [ref=e489]: Long Maxi Tulle Fancy Dress Up Outfits -Pink
              - generic [ref=e490] [cursor=pointer]:
                - generic [ref=e491]: 
                - text: Add to cart
          - list [ref=e493]:
            - listitem [ref=e494]:
              - link [ref=e495]:
                - /url: /product_details/22
                - generic [ref=e496]: 
                - text: View Product
        - generic [ref=e498]:
          - generic [ref=e499]:
            - generic [ref=e500]:
              - img [ref=e501]
              - heading [level=2] [ref=e502]: Rs. 1100
              - paragraph [ref=e503]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e504] [cursor=pointer]:
                - generic [ref=e505]: 
                - text: Add to cart
            - generic [ref=e506]:
              - heading [level=2] [ref=e507]: Rs. 1100
              - paragraph [ref=e508]: Sleeveless Unicorn Print Fit & Flare Net Dress - Multi
              - generic [ref=e509] [cursor=pointer]:
                - generic [ref=e510]: 
                - text: Add to cart
          - list [ref=e512]:
            - listitem [ref=e513]:
              - link [ref=e514]:
                - /url: /product_details/23
                - generic [ref=e515]: 
                - text: View Product
        - generic [ref=e517]:
          - generic [ref=e518]:
            - generic [ref=e519]:
              - img [ref=e520]
              - heading [level=2] [ref=e521]: Rs. 849
              - paragraph [ref=e522]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e523] [cursor=pointer]:
                - generic [ref=e524]: 
                - text: Add to cart
            - generic [ref=e525]:
              - heading [level=2] [ref=e526]: Rs. 849
              - paragraph [ref=e527]: Colour Blocked Shirt – Sky Blue
              - generic [ref=e528] [cursor=pointer]:
                - generic [ref=e529]: 
                - text: Add to cart
          - list [ref=e531]:
            - listitem [ref=e532]:
              - link [ref=e533]:
                - /url: /product_details/24
                - generic [ref=e534]: 
                - text: View Product
        - generic [ref=e536]:
          - generic [ref=e537]:
            - generic [ref=e538]:
              - img [ref=e539]
              - heading [level=2] [ref=e540]: Rs. 1299
              - paragraph [ref=e541]:
                - text: Pure Cotton V-Neck
                - link [ref=e542] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e543]
                  - text: T-Shirt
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
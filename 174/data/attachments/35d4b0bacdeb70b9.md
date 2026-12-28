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
          - generic [active] [ref=f7e1]:
            - generic [ref=f7e9]:
              - link [ref=f7e10] [cursor=pointer]:
                - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CDaiUgFwya6GmH-Dprr4P49XkuA-4w73riwHi787iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QQs_tN_PWAVwM46FA96q5ZizrJjILMrVKV3_FBMnXuuh6VxF37knoBQQSB_kyPxwBoojgepCB6t9pZDGoR5T3XrSMvx98HxFLNjuqKdKJnFNET-WoL-fmjytUq7aYiuFEvY-cMf9eIDApp3dwMCFtLJNT8xtHKF3GzXKhhaEyBb1QbvP-C1QZ_hGNl-jX4mra6M8d6PWqrCUy1wqBUoyViJxbgj8zkaXD8rIANsMi68TJ3f4_qEHQO_a3hoXy5eIymH9fcUuSs18tGoIrbPO7rukwHT-KjRFjPfL_zGc2s2ro0GY_x3UBX5mjW4ZOG2_h2LLxMB8dwe-xGHOGfr_mv8AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpYuIbfn5P2mANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjW69-fk_aYAxXgtMsBHeMqGfeIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIoebfn5P2mAMV4LTLAR3jKhn3EAEYASAAEgLhEfD_BwE&num=1&cid=CAQSmQIAogo4dRFpL1Lg1CtadjM2l-gC37f-O2pEnAgNBHRVy0k5aboO6LIoo1bll58gEHrSfHFRf7PdxKMdUbqNKdYv5SvWWoW4145UeT87SX5Uvdl9IP8uABzEXH3-42xrL9vpNc7XJfv_9QFt1YS0Zhq9wfL5K7W_BkVZ9dPtpjSyAVEwAFrez7FSYwFBgmV5AMdK8CpnLclj7GaBQwjDxJ0Jf5X9kIvBgFMUq899Ss-Vs6wuqTtu_-jkPTrbe0cEJgwEAGGjd-u8_aX635yzreLcTmv8GEVvMGsI6mzw_es5ud94P2HQEqzLzM-i9FG6EtCCBYpLoxNJ0ioNaepaU0blO6mroTSYjvfrJSblKbNozj-vIzWR6UWvRBgB&sig=AOD64_2niIELN2X0_AKvmC1__RCYIRkXEQ&rf=1&nb=19&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
                - img [ref=f7e11]
              - generic "Google Chrome" [ref=f7e12]:
                - link "Use Google Chrome" [ref=f7e13] [cursor=pointer]:
                  - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CDaiUgFwya6GmH-Dprr4P49XkuA-4w73riwHi787iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QQs_tN_PWAVwM46FA96q5ZizrJjILMrVKV3_FBMnXuuh6VxF37knoBQQSB_kyPxwBoojgepCB6t9pZDGoR5T3XrSMvx98HxFLNjuqKdKJnFNET-WoL-fmjytUq7aYiuFEvY-cMf9eIDApp3dwMCFtLJNT8xtHKF3GzXKhhaEyBb1QbvP-C1QZ_hGNl-jX4mra6M8d6PWqrCUy1wqBUoyViJxbgj8zkaXD8rIANsMi68TJ3f4_qEHQO_a3hoXy5eIymH9fcUuSs18tGoIrbPO7rukwHT-KjRFjPfL_zGc2s2ro0GY_x3UBX5mjW4ZOG2_h2LLxMB8dwe-xGHOGfr_mv8AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpYuIbfn5P2mANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjW69-fk_aYAxXgtMsBHeMqGfeIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIoebfn5P2mAMV4LTLAR3jKhn3EAEYASAAEgLhEfD_BwE&num=1&cid=CAQSmQIAogo4dRFpL1Lg1CtadjM2l-gC37f-O2pEnAgNBHRVy0k5aboO6LIoo1bll58gEHrSfHFRf7PdxKMdUbqNKdYv5SvWWoW4145UeT87SX5Uvdl9IP8uABzEXH3-42xrL9vpNc7XJfv_9QFt1YS0Zhq9wfL5K7W_BkVZ9dPtpjSyAVEwAFrez7FSYwFBgmV5AMdK8CpnLclj7GaBQwjDxJ0Jf5X9kIvBgFMUq899Ss-Vs6wuqTtu_-jkPTrbe0cEJgwEAGGjd-u8_aX635yzreLcTmv8GEVvMGsI6mzw_es5ud94P2HQEqzLzM-i9FG6EtCCBYpLoxNJ0ioNaepaU0blO6mroTSYjvfrJSblKbNozj-vIzWR6UWvRBgB&sig=AOD64_2niIELN2X0_AKvmC1__RCYIRkXEQ&rf=1&nb=0&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
              - link "Chrome is fast, secure, and convenient for all your devices." [ref=f7e15] [cursor=pointer]:
                - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CDaiUgFwya6GmH-Dprr4P49XkuA-4w73riwHi787iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QQs_tN_PWAVwM46FA96q5ZizrJjILMrVKV3_FBMnXuuh6VxF37knoBQQSB_kyPxwBoojgepCB6t9pZDGoR5T3XrSMvx98HxFLNjuqKdKJnFNET-WoL-fmjytUq7aYiuFEvY-cMf9eIDApp3dwMCFtLJNT8xtHKF3GzXKhhaEyBb1QbvP-C1QZ_hGNl-jX4mra6M8d6PWqrCUy1wqBUoyViJxbgj8zkaXD8rIANsMi68TJ3f4_qEHQO_a3hoXy5eIymH9fcUuSs18tGoIrbPO7rukwHT-KjRFjPfL_zGc2s2ro0GY_x3UBX5mjW4ZOG2_h2LLxMB8dwe-xGHOGfr_mv8AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpYuIbfn5P2mANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjW69-fk_aYAxXgtMsBHeMqGfeIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIoebfn5P2mAMV4LTLAR3jKhn3EAEYASAAEgLhEfD_BwE&num=1&cid=CAQSmQIAogo4dRFpL1Lg1CtadjM2l-gC37f-O2pEnAgNBHRVy0k5aboO6LIoo1bll58gEHrSfHFRf7PdxKMdUbqNKdYv5SvWWoW4145UeT87SX5Uvdl9IP8uABzEXH3-42xrL9vpNc7XJfv_9QFt1YS0Zhq9wfL5K7W_BkVZ9dPtpjSyAVEwAFrez7FSYwFBgmV5AMdK8CpnLclj7GaBQwjDxJ0Jf5X9kIvBgFMUq899Ss-Vs6wuqTtu_-jkPTrbe0cEJgwEAGGjd-u8_aX635yzreLcTmv8GEVvMGsI6mzw_es5ud94P2HQEqzLzM-i9FG6EtCCBYpLoxNJ0ioNaepaU0blO6mroTSYjvfrJSblKbNozj-vIzWR6UWvRBgB&sig=AOD64_2niIELN2X0_AKvmC1__RCYIRkXEQ&rf=1&nb=7&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
                - generic [ref=f7e16]:
                  - text: Chrome is fast, secure, and
                  - text: convenient for all your devices.
              - link "Download" [ref=f7e17] [cursor=pointer]:
                - /url: https://www.googleadservices.com/pagead/aclk?sa=L&ai=CDaiUgFwya6GmH-Dprr4P49XkuA-4w73riwHi787iohWwkB8QASD9tJ6VAWC7BqABjpDcsSjIAQGoAwHIA8sEqgSCAk_QQs_tN_PWAVwM46FA96q5ZizrJjILMrVKV3_FBMnXuuh6VxF37knoBQQSB_kyPxwBoojgepCB6t9pZDGoR5T3XrSMvx98HxFLNjuqKdKJnFNET-WoL-fmjytUq7aYiuFEvY-cMf9eIDApp3dwMCFtLJNT8xtHKF3GzXKhhaEyBb1QbvP-C1QZ_hGNl-jX4mra6M8d6PWqrCUy1wqBUoyViJxbgj8zkaXD8rIANsMi68TJ3f4_qEHQO_a3hoXy5eIymH9fcUuSs18tGoIrbPO7rukwHT-KjRFjPfL_zGc2s2ro0GY_x3UBX5mjW4ZOG2_h2LLxMB8dwe-xGHOGfr_mv8AEo7Wwt8UFiAXG5d34VoAH44nNIqgHqeuxAqgHp8yxAqgH4tixAqgHqO2xAqgHpr4bqAfMzrECqAfz0RuoB5bYG6gHqpuxAqgHjs4bqAeT2BuoB_DgG6gH7paxAqgHr76xAqgHn-GxAqgHpuuxAqgH1ckbqAfZtrECqAeaBqgH_56xAqgH35-xAqgH-MKxAqgH-8KxAqgHwsixAtgHAdIIMwiAYRABGJ8DMgiKgoCAgICACDoPgECAwICAgICogAKog4AYSL39wTpYuIbfn5P2mANgAZoJNWh0dHBzOi8vd3d3Lmdvb2dsZS5jb20vaW50bC9lbl91ay9jaHJvbWUvZHIvZG93bmxvYWQvsQlTa0Zli0eKkIAKAcgLAeALAaIMJWIXChVjb20uZ29vZ2xlLmNocm9tZS5pb3NqAgoAeAGIAQGQAQGqDQJHQsgNAeoNEwjW69-fk_aYAxXgtMsBHeMqGfeIDgnYEwyIFALQFQGYFgHKFgIKAPgWAYAXAbIXBBgBUAa6FwI4AbIYCRIC3mgYASIBANAYAegYAbIZAS_CGQIIAQ&gclid=EAIaIQobChMIoebfn5P2mAMV4LTLAR3jKhn3EAEYASAAEgLhEfD_BwE&num=1&cid=CAQSmQIAogo4dRFpL1Lg1CtadjM2l-gC37f-O2pEnAgNBHRVy0k5aboO6LIoo1bll58gEHrSfHFRf7PdxKMdUbqNKdYv5SvWWoW4145UeT87SX5Uvdl9IP8uABzEXH3-42xrL9vpNc7XJfv_9QFt1YS0Zhq9wfL5K7W_BkVZ9dPtpjSyAVEwAFrez7FSYwFBgmV5AMdK8CpnLclj7GaBQwjDxJ0Jf5X9kIvBgFMUq899Ss-Vs6wuqTtu_-jkPTrbe0cEJgwEAGGjd-u8_aX635yzreLcTmv8GEVvMGsI6mzw_es5ud94P2HQEqzLzM-i9FG6EtCCBYpLoxNJ0ioNaepaU0blO6mroTSYjvfrJSblKbNozj-vIzWR6UWvRBgB&sig=AOD64_2niIELN2X0_AKvmC1__RCYIRkXEQ&rf=1&nb=8&adurl=https://ad.doubleclick.net/ddm/trackclk/N5295.5087813DEMANDGEN/B34618049.435739224%3Bdc_trk_aid%3D628518597%3Bdc_trk_cid%3D246757563%3Bdc_lat%3D%3Bdc_rdid%3D%3Btag_for_child_directed_treatment%3D%3Btfua%3D%3Bgdpr%3D%24%7BGDPR%7D%3Bgdpr_consent%3D%24%7BGDPR_CONSENT_755%7D%3Bltd%3D%3Bdc_tdv%3D1%3Bdc_pubid%3D8%3Fgad_source%3D5%26gad_campaignid%3D23338644166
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
              - paragraph [ref=e191]:
                - text: Stylish Dress
                - link [ref=e192] [cursor=pointer]:
                  - img [ref=e194]
                  - text: Dress e-commerce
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
              - paragraph [ref=e309]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e310] [cursor=pointer]:
                - generic [ref=e311]: 
                - text: Add to cart
            - generic [ref=e312]:
              - heading [level=2] [ref=e313]: Rs. 359
              - paragraph [ref=e314]: Half Sleeves Top Schiffli Detailing - Pink
              - generic [ref=e315] [cursor=pointer]:
                - generic [ref=e316]: 
                - text: Add to cart
          - list [ref=e318]:
            - listitem [ref=e319]:
              - link [ref=e320]:
                - /url: /product_details/12
                - generic [ref=e321]: 
                - text: View Product
        - generic [ref=e323]:
          - generic [ref=e324]:
            - generic [ref=e325]:
              - img [ref=e326]
              - heading [level=2] [ref=e327]: Rs. 278
              - paragraph [ref=e328]: Frozen Tops For Kids
              - generic [ref=e329] [cursor=pointer]:
                - generic [ref=e330]: 
                - text: Add to cart
            - generic [ref=e331]:
              - heading [level=2] [ref=e332]: Rs. 278
              - paragraph [ref=e333]: Frozen Tops For Kids
              - generic [ref=e334] [cursor=pointer]:
                - generic [ref=e335]: 
                - text: Add to cart
          - list [ref=e337]:
            - listitem [ref=e338]:
              - link [ref=e339]:
                - /url: /product_details/13
                - generic [ref=e340]: 
                - text: View Product
        - generic [ref=e342]:
          - generic [ref=e343]:
            - generic [ref=e344]:
              - img [ref=e345]
              - heading [level=2] [ref=e346]: Rs. 679
              - paragraph [ref=e347]: Full Sleeves Top Cherry - Pink
              - generic [ref=e348] [cursor=pointer]:
                - generic [ref=e349]: 
                - text: Add to cart
            - generic [ref=e350]:
              - heading [level=2] [ref=e351]: Rs. 679
              - paragraph [ref=e352]: Full Sleeves Top Cherry - Pink
              - generic [ref=e353] [cursor=pointer]:
                - generic [ref=e354]: 
                - text: Add to cart
          - list [ref=e356]:
            - listitem [ref=e357]:
              - link [ref=e358]:
                - /url: /product_details/14
                - generic [ref=e359]: 
                - text: View Product
        - generic [ref=e361]:
          - generic [ref=e362]:
            - generic [ref=e363]:
              - img [ref=e364]
              - heading [level=2] [ref=e365]: Rs. 315
              - paragraph [ref=e366]: Printed Off Shoulder Top - White
              - generic [ref=e367] [cursor=pointer]:
                - generic [ref=e368]: 
                - text: Add to cart
            - generic [ref=e369]:
              - heading [level=2] [ref=e370]: Rs. 315
              - paragraph [ref=e371]: Printed Off Shoulder Top - White
              - generic [ref=e372] [cursor=pointer]:
                - generic [ref=e373]: 
                - text: Add to cart
          - list [ref=e375]:
            - listitem [ref=e376]:
              - link [ref=e377]:
                - /url: /product_details/15
                - generic [ref=e378]: 
                - text: View Product
        - generic [ref=e380]:
          - generic [ref=e381]:
            - generic [ref=e382]:
              - img [ref=e383]
              - heading [level=2] [ref=e384]: Rs. 478
              - paragraph [ref=e385]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e386] [cursor=pointer]:
                - generic [ref=e387]: 
                - text: Add to cart
            - generic [ref=e388]:
              - heading [level=2] [ref=e389]: Rs. 478
              - paragraph [ref=e390]: Sleeves Top and Short - Blue & Pink
              - generic [ref=e391] [cursor=pointer]:
                - generic [ref=e392]: 
                - text: Add to cart
          - list [ref=e394]:
            - listitem [ref=e395]:
              - link [ref=e396]:
                - /url: /product_details/16
                - generic [ref=e397]: 
                - text: View Product
        - generic [ref=e399]:
          - generic [ref=e400]:
            - generic [ref=e401]:
              - img [ref=e402]
              - heading [level=2] [ref=e403]: Rs. 1200
              - paragraph [ref=e404]: Little Girls Mr. Panda Shirt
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
              - generic [ref=e541] [cursor=pointer]:
                - generic [ref=e542]: 
                - text: Add to cart
            - generic [ref=e543]:
              - heading [level=2] [ref=e544]: Rs. 1299
              - paragraph [ref=e545]: Pure Cotton V-Neck T-Shirt
              - generic [ref=e546] [cursor=pointer]:
                - generic [ref=e547]: 
                - text: Add to cart
          - list [ref=e549]:
            - listitem [ref=e550]:
              - link [ref=e551]:
                - /url: /product_details/28
                - generic [ref=e552]: 
                - text: View Product
        - generic [ref=e554]:
          - generic [ref=e555]:
            - generic [ref=e556]:
              - img [ref=e557]
              - heading [level=2] [ref=e558]: Rs. 1000
              - paragraph [ref=e559]: Green Side Placket Detail T-Shirt
              - generic [ref=e560] [cursor=pointer]:
                - generic [ref=e561]: 
                - text: Add to cart
            - generic [ref=e562]:
              - heading [level=2] [ref=e563]: Rs. 1000
              - paragraph [ref=e564]: Green Side Placket Detail T-Shirt
              - generic [ref=e565] [cursor=pointer]:
                - generic [ref=e566]: 
                - text: Add to cart
          - list [ref=e568]:
            - listitem [ref=e569]:
              - link [ref=e570]:
                - /url: /product_details/29
                - generic [ref=e571]: 
                - text: View Product
        - generic [ref=e573]:
          - generic [ref=e574]:
            - generic [ref=e575]:
              - img [ref=e576]
              - heading [level=2] [ref=e577]: Rs. 1500
              - paragraph [ref=e578]:
                - text: Premium Polo
                - link [ref=e579] [cursor=pointer]:
                  - /url: "#"
                  - img [ref=e580]
                  - text: T-Shirts
              - generic [ref=e582] [cursor=pointer]:
                - generic [ref=e583]: 
                - text: Add to cart
            - generic [ref=e584]:
              - heading [level=2] [ref=e585]: Rs. 1500
              - paragraph [ref=e586]: Premium Polo T-Shirts
              - generic [ref=e587] [cursor=pointer]:
                - generic [ref=e588]: 
                - text: Add to cart
          - list [ref=e590]:
            - listitem [ref=e591]:
              - link [ref=e592]:
                - /url: /product_details/30
                - generic [ref=e593]: 
                - text: View Product
        - generic [ref=e595]:
          - generic [ref=e596]:
            - generic [ref=e597]:
              - img [ref=e598]
              - heading [level=2] [ref=e599]: Rs. 850
              - paragraph [ref=e600]: Pure Cotton Neon Green Tshirt
              - generic [ref=e601] [cursor=pointer]:
                - generic [ref=e602]: 
                - text: Add to cart
            - generic [ref=e603]:
              - heading [level=2] [ref=e604]: Rs. 850
              - paragraph [ref=e605]: Pure Cotton Neon Green Tshirt
              - generic [ref=e606] [cursor=pointer]:
                - generic [ref=e607]: 
                - text: Add to cart
          - list [ref=e609]:
            - listitem [ref=e610]:
              - link [ref=e611]:
                - /url: /product_details/31
                - generic [ref=e612]: 
                - text: View Product
        - generic [ref=e614]:
          - generic [ref=e615]:
            - generic [ref=e616]:
              - img [ref=e617]
              - heading [level=2] [ref=e618]: Rs. 799
              - paragraph [ref=e619]: Soft Stretch Jeans
              - generic [ref=e620] [cursor=pointer]:
                - generic [ref=e621]: 
                - text: Add to cart
            - generic [ref=e622]:
              - heading [level=2] [ref=e623]: Rs. 799
              - paragraph [ref=e624]: Soft Stretch Jeans
              - generic [ref=e625] [cursor=pointer]:
                - generic [ref=e626]: 
                - text: Add to cart
          - list [ref=e628]:
            - listitem [ref=e629]:
              - link [ref=e630]:
                - /url: /product_details/33
                - generic [ref=e631]: 
                - text: View Product
        - generic [ref=e633]:
          - generic [ref=e634]:
            - generic [ref=e635]:
              - img [ref=e636]
              - heading [level=2] [ref=e637]: Rs. 1200
              - paragraph [ref=e638]: Regular Fit Straight Jeans
              - generic [ref=e639] [cursor=pointer]:
                - generic [ref=e640]: 
                - text: Add to cart
            - generic [ref=e641]:
              - heading [level=2] [ref=e642]: Rs. 1200
              - paragraph [ref=e643]: Regular Fit Straight Jeans
              - generic [ref=e644] [cursor=pointer]:
                - generic [ref=e645]: 
                - text: Add to cart
          - list [ref=e647]:
            - listitem [ref=e648]:
              - link [ref=e649]:
                - /url: /product_details/35
                - generic [ref=e650]: 
                - text: View Product
        - generic [ref=e652]:
          - generic [ref=e653]:
            - generic [ref=e654]:
              - img [ref=e655]
              - heading [level=2] [ref=e656]: Rs. 1400
              - paragraph [ref=e657]: Grunt Blue Slim Fit Jeans
              - generic [ref=e658] [cursor=pointer]:
                - generic [ref=e659]: 
                - text: Add to cart
            - generic [ref=e660]:
              - heading [level=2] [ref=e661]: Rs. 1400
              - paragraph [ref=e662]: Grunt Blue Slim Fit Jeans
              - generic [ref=e663] [cursor=pointer]:
                - generic [ref=e664]: 
                - text: Add to cart
          - list [ref=e666]:
            - listitem [ref=e667]:
              - link [ref=e668]:
                - /url: /product_details/37
                - generic [ref=e669]: 
                - text: View Product
        - generic [ref=e671]:
          - generic [ref=e672]:
            - generic [ref=e673]:
              - img [ref=e674]
              - heading [level=2] [ref=e675]: Rs. 2300
              - paragraph [ref=e676]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e677] [cursor=pointer]:
                - generic [ref=e678]: 
                - text: Add to cart
            - generic [ref=e679]:
              - heading [level=2] [ref=e680]: Rs. 2300
              - paragraph [ref=e681]: Rose Pink Embroidered Maxi Dress
              - generic [ref=e682] [cursor=pointer]:
                - generic [ref=e683]: 
                - text: Add to cart
          - list [ref=e685]:
            - listitem [ref=e686]:
              - link [ref=e687]:
                - /url: /product_details/38
                - generic [ref=e688]: 
                - text: View Product
        - generic [ref=e690]:
          - generic [ref=e691]:
            - generic [ref=e692]:
              - img [ref=e693]
              - heading [level=2] [ref=e694]: Rs. 3000
              - paragraph [ref=e695]: Cotton Silk Hand Block Print Saree
              - generic [ref=e696] [cursor=pointer]:
                - generic [ref=e697]: 
                - text: Add to cart
            - generic [ref=e698]:
              - heading [level=2] [ref=e699]: Rs. 3000
              - paragraph [ref=e700]: Cotton Silk Hand Block Print Saree
              - generic [ref=e701] [cursor=pointer]:
                - generic [ref=e702]: 
                - text: Add to cart
          - list [ref=e704]:
            - listitem [ref=e705]:
              - link [ref=e706]:
                - /url: /product_details/39
                - generic [ref=e707]: 
                - text: View Product
        - generic [ref=e709]:
          - generic [ref=e710]:
            - generic [ref=e711]:
              - img [ref=e712]
              - heading [level=2] [ref=e713]: Rs. 3500
              - paragraph [ref=e714]: Rust Red Linen Saree
              - generic [ref=e715] [cursor=pointer]:
                - generic [ref=e716]: 
                - text: Add to cart
            - generic [ref=e717]:
              - heading [level=2] [ref=e718]: Rs. 3500
              - paragraph [ref=e719]: Rust Red Linen Saree
              - generic [ref=e720] [cursor=pointer]:
                - generic [ref=e721]: 
                - text: Add to cart
          - list [ref=e723]:
            - listitem [ref=e724]:
              - link [ref=e725]:
                - /url: /product_details/40
                - generic [ref=e726]: 
                - text: View Product
        - generic [ref=e728]:
          - generic [ref=e729]:
            - generic [ref=e730]:
              - img [ref=e731]
              - heading [level=2] [ref=e732]: Rs. 5000
              - paragraph [ref=e733]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e734] [cursor=pointer]:
                - generic [ref=e735]: 
                - text: Add to cart
            - generic [ref=e736]:
              - heading [level=2] [ref=e737]: Rs. 5000
              - paragraph [ref=e738]: Beautiful Peacock Blue Cotton Linen Saree
              - generic [ref=e739] [cursor=pointer]:
                - generic [ref=e740]: 
                - text: Add to cart
          - list [ref=e742]:
            - listitem [ref=e743]:
              - link [ref=e744]:
                - /url: /product_details/41
                - generic [ref=e745]: 
                - text: View Product
        - generic [ref=e747]:
          - generic [ref=e748]:
            - generic [ref=e749]:
              - img [ref=e750]
              - heading [level=2] [ref=e751]: Rs. 1400
              - paragraph [ref=e752]: Lace Top For Women
              - generic [ref=e753] [cursor=pointer]:
                - generic [ref=e754]: 
                - text: Add to cart
            - generic [ref=e755]:
              - heading [level=2] [ref=e756]: Rs. 1400
              - paragraph [ref=e757]: Lace Top For Women
              - generic [ref=e758] [cursor=pointer]:
                - generic [ref=e759]: 
                - text: Add to cart
          - list [ref=e761]:
            - listitem [ref=e762]:
              - link [ref=e763]:
                - /url: /product_details/42
                - generic [ref=e764]: 
                - text: View Product
        - generic [ref=e766]:
          - generic [ref=e767]:
            - generic [ref=e768]:
              - img [ref=e769]
              - heading [level=2] [ref=e770]: Rs. 1389
              - paragraph [ref=e771]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e772] [cursor=pointer]:
                - generic [ref=e773]: 
                - text: Add to cart
            - generic [ref=e774]:
              - heading [level=2] [ref=e775]: Rs. 1389
              - paragraph [ref=e776]: GRAPHIC DESIGN MEN T SHIRT - BLUE
              - generic [ref=e777] [cursor=pointer]:
                - generic [ref=e778]: 
                - text: Add to cart
          - list [ref=e780]:
            - listitem [ref=e781]:
              - link [ref=e782]:
                - /url: /product_details/43
                - generic [ref=e783]: 
                - text: View Product
      - generic [ref=e784]:
        - heading [level=2] [ref=e785]: recommended items
        - generic [ref=e786]:
          - generic [ref=e787]:
            - generic [ref=e791]:
              - img [ref=e792]
              - heading [level=2] [ref=e793]: Rs. 500
              - paragraph [ref=e794]: Blue Top
              - generic [ref=e795] [cursor=pointer]:
                - generic [ref=e796]: 
                - text: Add to cart
            - generic [ref=e800]:
              - img [ref=e801]
              - heading [level=2] [ref=e802]: Rs. 400
              - paragraph [ref=e803]: Men Tshirt
              - generic [ref=e804] [cursor=pointer]:
                - generic [ref=e805]: 
                - text: Add to cart
            - generic [ref=e809]:
              - img [ref=e810]
              - heading [level=2] [ref=e811]: Rs. 1000
              - paragraph [ref=e812]: Rs. 1000
              - generic [ref=e813] [cursor=pointer]:
                - generic [ref=e814]: 
                - text: Add to cart
            - text:   
          - link [ref=e815]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e816]: 
          - link [ref=e817]:
            - /url: "#recommended-item-carousel"
            - generic [ref=e818]: 
  - insertion [ref=e820]
  - contentinfo [ref=e822]:
    - generic [ref=e827]:
      - heading [level=2] [ref=e828]: Subscription
      - generic [ref=e829]:
        - textbox [ref=e830]:
          - /placeholder: Your email address
        - button [ref=e831] [cursor=pointer]:
          - generic [ref=e832]: 
        - paragraph [ref=e833]: Get the most recent updates from our site and be updated your self...
    - paragraph [ref=e837]: Copyright © 2021 All rights reserved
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
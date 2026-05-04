# Mapping Between HTML5/Third-Party Framework Configuration Items and HarmonyOS Configuration Items

#### Mapping Between HTML5 autocomplete and HarmonyOS ContentType

| 
Input Scenario

 | 

\[HTML5\] autocomplete

 | 

\[ArkUI\] ContentType

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

Nickname

 | 

nickname

 | 

NICKNAME

 | 

Nickname, for example, Vivian.

 |
| 

Name

 | 

name

 | 

PERSON\_FULL\_NAME

 | 

Full name, for example, John Smith.

 |
| 

Last name

 | 

family-name

 | 

PERSON\_LAST\_NAME

 | 

Last name, for example, Smith.

 |
| 

First name

 | 

given-name

 | 

PERSON\_FIRST\_NAME

 | 

First name, for example, John.

 |
| 

Mobile number

 | 

tel-national

 | 

PHONE\_NUMBER

 | 

Mobile number, for example, 188\*\*\*\*\*\*88.

 |
| 

Email address

 | 

email

 | 

EMAIL\_ADDRESS

 | 

Email address, for example, a\*\*\*\*t@huawei.com.

 |
| 

ID card number

 | 

id-card-number

 | 

ID\_CARD\_NUMBER

 | 

ID card number, for example, 3201\*\*\*\*\*\*\*\*\*\*\*123.

 |
| 

Address

 | 

street-address

 | 

FULL\_STREET\_ADDRESS

 | 

Detailed address with street information, for example, No. 98 Yulan Road, Yuhua Street.

 |
| 

Nationality

 | 

country

 | 

COUNTRY\_ADDRESS

 | 

Nationality, for example, **China**.

 |
| 

Passport number

 | 

passport-number

 | 

PASSPORT\_NUMBER

 | 

Passport number, for example, **G\*\*\*\*\*\*\*1**.

 |
| 

Expiration date

 | 

validity

 | 

VALIDITY

 | 

Expiration date, for example, **2025-1-1**.

 |
| 

Place of issue

 | 

issue-at

 | 

ISSUE\_AT

 | 

Place of issue, for example, **Guangdong**.

 |
| 

License plate number

 | 

license-plate

 | 

LICENSE\_PLATE

 | 

License plate number, for example, **A\*\*\*\*\*1**.

 |
| 

Organization name

 | 

organization

 | 

ORGANIZATION

 | 

Organization name, for example, **Shenzhen XX Co., Ltd**.

 |
| 

Tax ID

 | 

tax-id

 | 

TAX\_ID

 | 

Tax ID, for example, **2020\*\*\*\*\*\*\*\*\*\*\*000**.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/HkGSJOYJQXu6FaQ6BpYJew/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8443F122C12E1216C6EC2982DBF4F8BD13DEFE1490531A09FEABF73469413E16)

For **autocomplete**, **name** and the combination of **family-name** and **given-name** cannot be used in the same form at the same time, except the scenario of passport information filling.

#### Mapping Between React Native textContentType and HarmonyOS ContentType

| 
Input Scenario

 | 

\[React Native\] textContentType

 | 

\[ArkUI\] ContentType

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

Nickname

 | 

nickname

 | 

NICKNAME

 | 

Nickname, for example, Vivian.

 |
| 

Name

 | 

name

 | 

PERSON\_FULL\_NAME

 | 

Full name, for example, John Smith.

 |
| 

Last name

 | 

familyName

 | 

PERSON\_LAST\_NAME

 | 

Last name, for example, Smith.

 |
| 

First name

 | 

givenName

 | 

PERSON\_FIRST\_NAME

 | 

First name, for example, John.

 |
| 

Mobile number

 | 

telephoneNumber

 | 

PHONE\_NUMBER

 | 

Mobile number, for example, 188\*\*\*\*\*\*88.

 |
| 

Email address

 | 

emailAddress

 | 

EMAIL\_ADDRESS

 | 

Email address, for example, a\*\*\*\*t@huawei.com.

 |
| 

ID card number

 | 

idCardNumber

 | 

ID\_CARD\_NUMBER

 | 

ID card number, for example, 3201\*\*\*\*\*\*\*\*\*\*\*123.

 |
| 

Full address

 | 

formatAddress

 | 

FORMAT\_ADDRESS

 | 

Full address, for example, No.98 Yulan Road, Yuhua Street, Yuhuatai District, Nanjing City, Jiangsu Province, China.

 |
| 

Detailed address with street information

 | 

fullStreetAddress

 | 

FULL\_STREET\_ADDRESS

 | 

Detailed address with street information, for example, No. 98 Yulan Road, Yuhua Street.

 |
| 

Detailed address

 | 

detailInfoWithoutStreet

 | 

DETAIL\_INFO\_WITHOUT\_STREET

 | 

Detailed address without street information, for example, No. 98 Yulan Road.

 |
| 

Nationality

 | 

countryName

 | 

COUNTRY\_ADDRESS

 | 

Nationality, for example, **China**.

 |
| 

Passport number

 | 

passportNumber

 | 

PASSPORT\_NUMBER

 | 

Passport number, for example, **G\*\*\*\*\*\*\*1**.

 |
| 

Expiration date

 | 

validity

 | 

VALIDITY

 | 

Expiration date, for example, **2025-1-1**.

 |
| 

Place of issue

 | 

issueAt

 | 

ISSUE\_AT

 | 

Place of issue, for example, **Guangdong**.

 |
| 

License plate number

 | 

licensePlate

 | 

LICENSE\_PLATE

 | 

License plate number, for example, **A\*\*\*\*\*1**.

 |
| 

Organization name

 | 

organization

 | 

ORGANIZATION

 | 

Organization name, for example, **Shenzhen XX Co., Ltd**.

 |
| 

Tax ID

 | 

taxId

 | 

TAX\_ID

 | 

Tax ID, for example, **2020\*\*\*\*\*\*\*\*\*\*\*000**.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Yne9Gm2sS7KzHA_hHQ0Wrg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=61870D20BF9D5FF7865918C5A01EA9FA69ED0ED3DD581A2EA5E83FB20F32BCF3)

For **textContentType**, **name** and the combination of **familyName** and **givenName** cannot be used in the same form at the same time, except the scenario of passport information filling.

[51jobs Scraper](https://apify.com/saswave/51jobs-scraper?fpr=data)

## 51job Scraper – 高性能前程无忧 (51jobs.com) 职位信息抓取工具

Popular chinese jobboard scraper.

Collect job information about salary, description, location, experience needed, company infos and more

A fast, reliable, and scalable 51job (前程无忧) job scraper designed to extract detailed job listing information directly from 51jobs.com search results.
Perfect for HR teams, recruiters, market researchers, analysts, and job market intelligence platforms.

This scraper collects salary, job descriptions, company details, experience requirements, location data, metadata, and more. In clean, structured JSON.

## ⭐ Features

### 🔍 Extract Comprehensive 51job Job Listing Data

For every job posting, the scraper captures:

Job ID & job title

Salary range (min/max + formatted string)

Job description / responsibilities

Experience requirements

Degree / education requirements

Job tags & benefits

Job type (full-time, intern, etc.)

Posting date & update timestamps

Geo-location (city, district, longitude/latitude)

Industry categories

URL to the full job post

## 🏢 Collect Detailed Company Information

Company name & full official name

Company size

Company type (e.g., 民营 / 外企 / 国企)

Industry classification

Company logo

HR contact details (when available)

Company profile URL

## 🧭 Extended Metadata Extraction

The scraper also captures rich metadata useful for analytics:

HR tags (e.g., 简历处理快)

Recruitment labels (e.g., 欢迎应届生)

Welfare & benefits (五险一金, 绩效奖金, etc.)

Is the company hiring actively

Remote work availability

Is the listing promoted / recommended

This is ideal for job market trend analysis or building recruitment intelligence datasets.

## 🚀 Why Use This 51job Scraper?

✔️ Automates large-scale job data extraction

✔️ Captures more fields than typical scrapers

✔️ Great for labor market research and HR analytics

✔️ Clean, structured JSON ready for pipelines & dashboards

✔️ Supports scraping multiple search result URLs

✔️ Handles modern 51job API-style responses

## 📥 Input Usage

Provide one or more 51job search result URLs.
The scraper will crawl each URL and extract all job listings from the page.

Input Example

```
{
  "url":"",
  "max_page":0,
  "max_results":0,
}
```

## Ouput example

```
{
  "property": "{\"isInitiative\":\"是\",\"pageCode\":\"sou|sou|soulb\",\"shortPageCode\":\"sou|sou|soulb\",\"searchType\":\"手动搜索职位\",\"jobRank\":\"2\",\"policyId\":\"{}\",\"keyword\":\"法国\",\"pageNum\":\"1\",\"requestId\":\"46446b0cc1da837652c3ed68fafc0e63\",\"jobType\":\"0\"}",
  "jobId": "154242431",
  "jobType": "0",
  "jobName": "法国奢侈品zilli   高级导购",
  "jobTags": [
    "2年",
    "大专",
    "五险一金",
    "绩效奖金",
    "销售"
  ],
  "jobNumString": "",
  "workAreaCode": "180205",
  "jobAreaCode": "180200",
  "jobAreaString": "武汉·武昌区",
  "hrefAreaPinYin": "wuhan-wcq",
  "jobAreaLevelDetail": {
    "provinceCode": "180000",
    "provinceString": "湖北省",
    "cityCode": "180200",
    "cityString": "武汉",
    "districtString": "武昌区",
    "landMarkString": ""
  },
  "provideSalaryString": "5千-1万",
  "issueDateString": "2024-10-16 15:48:43",
  "confirmDateString": "2024-09-23 10:42:01",
  "workYear": "4",
  "workYearString": "2年",
  "degreeString": "大专",
  "industryType1": "22",
  "industryType2": "22",
  "industryType1Str": "批发/零售",
  "industryType2Str": "批发/零售",
  "funcType1Code": "5115",
  "funcType2Code": "",
  "major1Str": "",
  "major2Str": "",
  "encCoId": "BGUAZFE0UW8GZANpVTU",
  "companyName": "北京金方同瑞贸易",
  "fullCompanyName": "北京金方同瑞贸易有限责任公司",
  "companyLogo": "https://img04.51jobcdn.com/im/mkt/app/51job_phone/app/homelogo/new/home_logo_default_retail.png?version=20241112",
  "companyTypeString": "民营",
  "companySizeString": "150-500人",
  "companySizeCode": "3",
  "companyIndustryType1Str": "批发/零售",
  "companyIndustryType2Str": "批发/零售",
  "hrUid": "18204209",
  "hrName": "HR",
  "smallHrLogoUrl": "http://img01.51jobcdn.com/imehire/userportrait/default/li_portrait_female_003_small.png?version=20240920",
  "hrPosition": "HR",
  "hrMedalTitle": "",
  "hrMedalLevel": "",
  "showHrMedalTitle": true,
  "hrIsOnline": false,
  "isOnline": false,
  "hrLabels": [
    "简历处理快"
  ],
  "updateDateTime": "2024-11-27 00:12:53",
  "lon": "114.345175",
  "lat": "30.563347",
  "isCommunicate": false,
  "isFromXyx": false,
  "isIntern": false,
  "isModelEmployer": false,
  "isQuickFeedback": false,
  "isPromotion": false,
  "isApply": false,
  "isExpire": false,
  "jobHref": "https://jobs.51job.com/wuhan-wcq/154242431.html?s=sou_sou_soulb&t=0_0&req=46446b0cc1da837652c3ed68fafc0e63",
  "jobDescribe": "一、岗位职责:\r\n1、根据公司服务标准，向顾客介绍、展示商品。\r\n2、服从店长管理，根据店面月度销售指标，达成个人销售任务。\r\n3、保障库存商品的销售供应，及时调整、清点货品。\r\n4、依据公司的陈列规定，负责店面产品陈列工作。\r\n5、负责销售区域及库房的卫生、清洁工作。\r\n6、遵守公司各项规章制度及业务规范。\r\n7、指引顾客消费，主动向顾客介绍产品的服务内容及一般性保养方法。\r\n8、收集顾客意见及建议，及时向公司反馈。\r\n二、任职资格:\r\n1、性别不限，年龄20-38岁左右。\r\n2、热爱销售工作，具有1-3年以上销售经验，具备较强的服务意识及执行力，乐于学习、注重结果。\r\n3、具备较强的团队合作意识及良好的沟通能力。",
  "companyHref": "https://jobs.51job.com/all/coBGUAZFE0UW8GZANpVTU.html",
  "allowChatOnline": false,
  "ctmId": 6104128,
  "term": "0",
  "termStr": "全职",
  "landmarkId": "",
  "landmarkString": "",
  "retrieverName": "JobTermBasedRetriever",
  "exrInfo02": "{\"retrieverName\":\"JobTermBasedRetriever\",\"referJobId\":\"\",\"intentions\":\"\",\"adExtendFunc\":\"\",\"adExtendCity\":\"\",\"workFuncMixedLabelResultExrInfo\":\"\"}",
  "hrInfoType": 0,
  "isRemoteWork": false,
  "contactAllowed": "0",
  "contactDay": "",
  "contactTime": "",
  "hasHrMobile": true,
  "jobTagsForOrder": [
    "2年",
    "大专",
    "五险一金",
    "绩效奖金",
    "销售"
  ],
  "jobTagsList": [
    {
      "jobTagName": "2年"
    },
    {
      "jobTagName": "大专"
    },
    {
      "jobTagName": "五险一金"
    },
    {
      "jobTagName": "绩效奖金"
    },
    {
      "jobTagName": "销售"
    }
  ],
  "isAllowChat": true,
  "sesameLabelList": [
    {
      "labelName": "大学生就业贡献",
      "labelTranslateName": "欢迎应届生应聘",
      "labelCode": "college_employment_contribution",
      "labelDefinition": "据公开网络招聘信息显示，该企业在近1年内有发布过大学生就业岗位，助力大学生就业。"
    },
    {
      "labelName": "经营年限全国同行前5%",
      "labelTranslateName": "行业内常青树",
      "labelCode": "top_nationwide",
      "labelDefinition": "据工商登记信息显示，该企业相比其他同行业更早进入市场。"
    }
  ],
  "jobWelfareCodeDataList": [
    {
      "code": "100234",
      "chineseTitle": "五险一金",
      "englishTitle": "",
      "typeCode": "10035",
      "typeTitle": "福利待遇"
    },
    {
      "code": "100834",
      "chineseTitle": "绩效奖金",
      "englishTitle": "",
      "typeCode": "10035",
      "typeTitle": "福利待遇"
    }
  ],
  "jobSalaryMax": "10000",
  "jobSalaryMin": "5000",
  "isReprintJob": "0",
  "applyTimeText": "近7天有人投递",
  "triggerBatchDeliver": false,
  "jobReleaseType": "0",
  "jobScheme": "qiancheng://home/show_job_info?jobid=154242431&property=%7B%22isInitiative%22%3A%22%E6%98%AF%22%2C%22pageCode%22%3A%22sou%7Csou%7Csoulb%22%2C%22shortPageCode%22%3A%22sou%7Csou%7Csoulb%22%2C%22searchType%22%3A%22%E6%89%8B%E5%8A%A8%E6%90%9C%E7%B4%A2%E8%81%8C%E4%BD%8D%22%2C%22jobRank%22%3A%222%22%2C%22policyId%22%3A%22%7B%7D%22%2C%22keyword%22%3A%22%E6%B3%95%E5%9B%BD%22%2C%22pageNum%22%3A%221%22%2C%22requestId%22%3A%2246446b0cc1da837652c3ed68fafc0e63%22%2C%22jobType%22%3A%220%22%7D",
  "coId": "7060795"
}
```

## 📊 Use Cases

Labor market research & economic trend analysis

Recruiting automation & lead generation

Competitive profiling of employers

Aggregating Chinese job board data

Job-matching algorithms and AI talent platforms

Salary analysis & benchmarking

## ▶️ Start Scraping 51job Today

Run the 51job Scraper to quickly collect structured, high-quality data from China’s largest job marketplace.

If you need bulk scraping, filters, resume data, or company-level crawlers, I can help extend the actor.

## 🛟 SUPPORT

Share your runs with the developer team and create issues on error to help us improve actor quality.

You might discover edge case we didn't test yet

We stay available anytime
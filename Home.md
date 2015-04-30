## Table of Contents

* [Configuration](#configuration)
* [Resources](#resources)
  * [User](#user)
  * [Resume](#resume)
  * [Job](#job)
  * [Application](#application)
  * [TalentNetwork](#talent_network)

##Configuration
```ruby
Spear.config(options)
```
options is a hash:

  1. dev_key: Required. This key decide your permissions, and you can follow [this link](http://developer.careerbuilder.com/) to apply a DeveloperKey.

  2. use_test: Optional, default false. If set true, you can query, cannot modify(create, put, delete).

  3. project: optional, default null.

  4. saving_api: optional, default false. If set true, it'll save api info, you can view the api info details on [http://ci.hilotus.com](http://ci.hilotus.com). At the same time, project must be set.

  5. using_model: optional, default false, If set true, it'll encapsulate api response(hash) with a class.

##Resources

Introduce of api resouece.

###User
  1. [check_existing](http://api.careerbuilder.com/UserInfo.aspx)

  ```ruby
  Spear.check_existing(email, password)
  ```

  2. [create_user](http://api.careerbuilder.com/UserInfo.aspx)

  ```ruby
  data is a hash:

  # data exp:
  {
    FirstName: 'asdasdad',
    LastName: 'asdasdad',
    Email: 'ascacasc@sina.com.cn',
    Password: 'Qwer1234!',
    Phone: '+657777888999',
    City: 'Singapore',
    State: 'SG',
    CountryCode: 'SG',
    AllowNewsletterEmails: false,
    HostSite: 'T3',
    AllowPartnerEmails: false,
    AllowEventEmails: false,
    SendEmail: false,
    Gender: 'U',
    UserType: 'jobseeker',
    Status: 'active',
    Test: false
  }

  Spear.create_user(data)
  ```

  3. [retrieve_user](http://api.careerbuilder.com/UserInfo.aspx)
  ```ruby
  Spear.retrieve_user(user_external_id, password)
  ```

  4. [token_authenticate](http://api.careerbuilder.com/UserInfo.aspx)
  ```ruby
  # user_external_id is requitred
  # Generate redirect url for login to cb with user_external_id
  Spear.token_authenticate(user_external_id)
  ```

###Resume
  1. [parse_file](http://api.careerbuilder.com/ResumeInfo.aspx)

  ```ruby
  Spear.parse_file(file)
  ```

  2. [create_resume](http://api.careerbuilder.com/ResumeInfo.aspx)

  ```ruby
  data is a hash.

  # data exp:
  {
    ShowContactInfo: true,
    Title: 'asasdasdasd',
    ResumeText: 'albee009@gmail.com JobsCentral999',
    Visibility: true,
    CanRelocateNationally: false,
    CanRelocateInternationally: false,
    TotalYearsExperience: 1,
    HostSite: 'T3',
    DesiredJobTypes: 'ETFE',
    CompanyExperiences: [],
    Educations: [],
    Languages: [],
    CustomValues: []
  }

  Spear.create_resume(data)
  ```

  3. [edit_resume](http://api.careerbuilder.com/ResumeInfo.aspx)

  ```ruby
  data is a hash.

  # data exp:
  {
    ShowContactInfo: true,
    Title: 'asasdasdasd',
    ResumeText: 'albee009@gmail.com JobsCentral999',
    Visibility: true,
    CanRelocateNationally: false,
    CanRelocateInternationally: false,
    TotalYearsExperience: 1,
    HostSite: 'T3',
    DesiredJobTypes: 'ETFE',
    CompanyExperiences: [],
    Educations: [],
    Languages: [],
    CustomValues: [],
    ExternalID: 'asdasdsdaas'
  }

  Spear.create_resume(data)
  ```

  4. [own_all](http://api.careerbuilder.com/ResumeInfo.aspx)

  ```ruby
  Spear.own_all(user_external_id, host_site)
  ```

  5. [retrieve_resume](http://api.careerbuilder.com/ResumeInfo.aspx)

  ```ruby
  Spear.retrieve_resume(resume_external_id, user_external_id)
  ```

###Job
  1. [search_job](http://api.careerbuilder.com/Search/jobsearch/jobsearchinfo.aspx)

  ```ruby
  Spear.search_job(params={})
  ```

  2. [retrieve_job](http://api.careerbuilder.com/JobInfo.aspx)

  ```ruby
  Spear.retrieve_job(job_id)
  ```

###Application
  1. [history](http://api.careerbuilder.com/applicationHistoryInfo.aspx)

  ```ruby
  Spear.history(user_external_id)
  ```

  2. [create_application](http://api.careerbuilder.com/applicationpostinfo.aspx)

  ```ruby
  # HotSite and data[:JobDID] is required.
  Spear.create_application(host_site, data={})
  ```

  3. [application_blank](http://api.careerbuilder.com/ApplicationInfo.aspx)

  ```ruby
  # JobDID is required.
  Spear.application_blank(job_did)
  ```

  4. [application_submit](http://api.careerbuilder.com/ApplicationInfo.aspx)

  ```ruby
  # JobDID is required.
  # When add `Test` field to `request body` or `request query`, `Test` will be equal with `test` parameter.
  Spear.application_submit(job_did, questions=[], test=false)
  ```

  5. application_status
  ```ruby
  # ids: Application ids or JobId, if ids is jobId, email can't be blank.
  Spear.application_status(ids, email=nil)
  ```

###TalentNetwork
  1. [join_form_questions](http://api.careerbuilder.com/Talentnetwork.aspx#joinquestions)

  ```ruby
  Spear.join_form_questions(talent_network_did)
  ```

  2. [create_member](http://api.careerbuilder.com/Talentnetwork.aspx#membercreate)

  ```ruby
  data is a hash:

  data exp:
  {
    TalentNetworkDID: 'YourTalentNetworkDID',
    PreferredLanguage: 'USEnglish',
    AcceptPrivacy: true,
    AcceptTerms: false,
    ResumeWordDoc: '',
    JoinValues: [
      {Key: 'xxx', Value: 'some.email@example.com'},
      {Key: 'xxx', Value: 'AVAILABLENOW'}
    ]
  }

  Spear.create_member(data={})
  ```
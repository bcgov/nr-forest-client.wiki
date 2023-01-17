[Confluence Page](https://apps.nrs.gov.bc.ca/int/confluence/display/FSADT1/Naming+Conventions%2C+Code+Reviews+and+Best+Practices)

## **Naming conventions**  

- folders: everything in lowercase  
- files: keep suffix, for example: "TestClientService.java" 
- making name meaningful 
- avoid using acronym  

## **Repos**
- Commit: follow git [conventional commits](https://www.conventionalcommits.org/en/v1.0.0-beta.2/)  
  for example:  
  ```
  fix(fe:JIRA-1234)
  - commit message
  - refs: #[github_issue]
  ```
- Github issues: 
  - in the format of: `[jira number]: [task name]`
  - and put jira link inside the issue description
- Pull request: 
  in the format of: `Merge #[github_issue]: [task name]`
- Branch: 
  for example:  
  ```
  fix/fe/[jira number]-[task], or fix/fe/[task]
  ```
- Review process:

## **Contribution guideline**

## **Version management**

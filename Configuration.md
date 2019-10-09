Currently, I use environment variables to provide the flexibility to configure for different versions.

Tested on different version:
* https://cwiki.apache.org - Confluence 6.15.8

```python
In [3]: from selenium import webdriver 
   ...: from bs4 import BeautifulSoup 
   ...: import os, csv 
   ...:  
   ...: try: 
   ...:     home_url  = os.environ["HOME_URL"] 
   ...:     base_url  = os.environ["BASE_URL"] 
   ...:     space_key = os.environ["SPACE_KEY"] 
   ...: except: 
   ...:     print("Please define environment variable 'BASE_URL' and 'SPACE_KEY'.") 
   ...:     print("Ex: https://cwiki.apache.org/confluence/display/HADOOP") 
   ...:     print("    HOME_URL  = https://cwiki.apache.org/confluence") 
   ...:     print("    BASE_URL  = https://cwiki.apache.org") 
   ...:     print("    SPACE_KEY = HADOOP") 
   ...:     exit(1) 
   ...:  
   ...: with open(space_key+'_pageIds.csv','r') as f: 
   ...:     reader = csv.reader(f, delimiter=';') 
   ...:     pageIds = list(reader) 
   ...:  
   ...: driver = webdriver.Chrome() 
   ...: pageHistories = open(space_key+"_pageHistories.csv","w+")                                                                                                                                

In [4]: pageId = pageIds[5]                                                                                                                                                                      
In [5]: driver.get(home_url + "/pages/viewpreviousversions.action?pageId=" + pageId[2])                                                                                                          
In [6]: soup = BeautifulSoup(driver.page_source,"lxml")                                                                                                                                          
In [7]: table = soup.find(id = "page-history-container")                                                                                                                                         
In [8]: cols = table.select('td')                                                                                                                                                                
In [9]: cols[3]                                                                                                                                                                                  
Out[9]: 
<td class="contributors" style="white-space: normal;">
<div class="page-history-contributor-link" data-username="cdouglas">
<img alt="User icon: cdouglas" class="userLogo logo anonymous" src="/confluence/s/en_US/8100/6ef1ce95c788ac159314a8fa6387047b8d1cc9fb/_/images/icons/profilepics/anonymous.svg" title="cdouglas"/
> <span class="page-history-contributor-name"> <a class="url fn" href="    /confluence/display/~cdouglas
">Christopher Douglas</a></span>
</div>
</td>
```
```html
<td class="contributors" style="white-space: normal;">
    <div class="page-history-contributor-link" data-username="cdouglas">
        <img alt="User icon: cdouglas" class="userLogo logo anonymous" src="/confluence/s/en_US/8100/6ef1ce95c788ac159314a8fa6387047b8d1cc9fb/_/images/icons/profilepics/anonymous.svg" title="cdouglas" /> <span class="page-history-contributor-name"> <a class="url fn" href="    /confluence/display/~cdouglas
">Christopher Douglas</a></span>
    </div>
</td>
```
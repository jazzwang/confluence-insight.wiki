Currently, I use environment variables to provide the flexibility to configure for different versions.

Tested on different version:
* https://cwiki.apache.org - Confluence 6.15.8

```python
In [7]: table = soup.find(id = "page-history-container")                                                                                                                                         
In [8]: cols = table.select('td')                                                                                                                                                                
In [9]: cols[3]                                                                                                                                                                                  
Out[9]: 
```
```html
<td class="contributors" style="white-space: normal;">
    <div class="page-history-contributor-link" data-username="cdouglas">
        <img alt="User icon: cdouglas" class="userLogo logo anonymous" src="/confluence/s/en_US/8100/6ef1ce95c788ac159314a8fa6387047b8d1cc9fb/_/images/icons/profilepics/anonymous.svg" title="cdouglas" /> <span class="page-history-contributor-name"> <a class="url fn" href="    /confluence/display/~cdouglas
">Christopher Douglas</a></span>
    </div>
</td>
```
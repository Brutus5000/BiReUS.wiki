# About patching strategies
Choosing a patching strategy always comes with a trade-off:

The easiest way for the client is the instant patch, that can patch any version on the client to any version desired. The client needs to download only the minimum amount of patching volume (since nothing gets patched more than once). On the server side however, this requires loads of processing time and storage volume on the server, as the amount of required patches increases quadratically to the amount of total versions.

The easiest way on the server is the incremental patch. To patch any version X to any other version Y you need to apply all patches between X and Y in sequential order. This leads to minimum processing time and storage on the server, as the amount of required patches increases linear. On the client side however, this can lead to unnecessary download volume and patching, if the patches changes the same content multiple times.

There are also strategies, that try to compromise. Choosing the right strategy depends on your use case completely.

The key questions are:
* How often will you release new versions? What is the total number of versions expected?
* How redundant will your patching be? Do you expect to change the same content over and over? Or are you expecting "corrections" that will not be touched afterwards?

# Patching strategies in BiReUS
BiReUS comes with a defined set of patching strategies, that you need to set when creating a repository. It is planned, that you are able to implement your own strategy.

The builtin strategies are:
* Incremental patching
* Full instant patching (every patch to every patch)
* Major/minor patching
  * every 10th version is a "major" version
  * you can instant patch from any major version to any other major version
  * all versions between two major versions are "minor" versions
  * minor versions can only be instant-patched between two major versions

# Number crunching
The following shows some calculations of different strategies for unidirectional patching. For bidirectional patching, just double the numbers.

<table>
 <tr align="center">
  <td rowspan=2><h3># of versions</h3></td>
  <td colspan=4><h3># of patches for strategy</h3></td>
 </tr>
 <tr align="center">
  <td><h4>incremental</h4></td>
  <td><h4>instant</h4></td>
  <td><h4>major/minor</h4><i>(every 10th version major)</i></td>
  <td><h4>major/minor</h4><i>(every 5th version major)</i></td>
 </tr>
 <tr align="right">
  <td>1</td>
  <td>0</td>
  <td>0</td>
  <td>0</td>
  <td>0</td>
 </tr>
 <tr align="right">
  <td>2</td>
  <td>1</td>
  <td>1</td>
  <td>2</td>
  <td>2</td>
 </tr>
 <tr align="right">
  <td>3</td>
  <td>2</td>
  <td>3</td>
  <td>6</td>
  <td>6</td>
 </tr>
 <tr align="right">
  <td>4</td>
  <td>3</td>
  <td>6</td>
  <td>12</td>
  <td>12</td>
 </tr>
 <tr align="right">
  <td>5</td>
  <td>4</td>
  <td>10</td>
  <td>20</td>
  <td>20</td>
 </tr>
 <tr align="right">
  <td>6</td>
  <td>5</td>
  <td>15</td>
  <td>30</td>
  <td>22</td>
 </tr>
 <tr align="right">
  <td>7</td>
  <td>6</td>
  <td>21</td>
  <td>42</td>
  <td>26</td>
 </tr>
 <tr align="right">
  <td>8</td>
  <td>7</td>
  <td>28</td>
  <td>56</td>
  <td>32</td>
 </tr>
 <tr align="right">
  <td>9</td>
  <td>8</td>
  <td>36</td>
  <td>72</td>
  <td>40</td>
 </tr>
 <tr align="right">
  <td>10</td>
  <td>9</td>
  <td>45</td>
  <td>90</td>
  <td>52</td>
 </tr>
 <tr align="right">
  <td>11</td>
  <td>10</td>
  <td>55</td>
  <td>92</td>
  <td>54</td>
 </tr>
 <tr align="right">
  <td>12</td>
  <td>11</td>
  <td>66</td>
  <td>96</td>
  <td>58</td>
 </tr>
 <tr align="right">
  <td>13</td>
  <td>12</td>
  <td>78</td>
  <td>102</td>
  <td>64</td>
 </tr>
 <tr align="right">
  <td>14</td>
  <td>13</td>
  <td>91</td>
  <td>110</td>
  <td>72</td>
 </tr>
 <tr align="right">
  <td>15</td>
  <td>14</td>
  <td>105</td>
  <td>120</td>
  <td>86</td>
 </tr>
 <tr align="right">
  <td>20</td>
  <td>19</td>
  <td>190</td>
  <td>202</td>
  <td>122</td>
 </tr>
 <tr align="right">
  <td>25</td>
  <td>24</td>
  <td>300</td>
  <td>232</td>
  <td>160</td>
 </tr>
 <tr align="right">
  <td>30</td>
  <td>29</td>
  <td>435</td>
  <td>316</td>
  <td>200</td>
 </tr>
 <tr align="right">
  <td>40</td>
  <td>39</td>
  <td>780</td>
  <td>432</td>
  <td>286</td>
 </tr>
 <tr align="right">
  <td>50</td>
  <td>49</td>
  <td>1225</td>
  <td>550</td>
  <td>380</td>
 </tr>
 <tr align="right">
  <td>75</td>
  <td>74</td>
  <td>2775</td>
  <td>822</td>
  <td>650</td>
 </tr>
 <tr align="right">
  <td>100</td>
  <td>99</td>
  <td>4950</td>
  <td>1170</td>
  <td>970</td>
 </tr>
 <tr align="right">
  <td>125</td>
  <td>124</td>
  <td>7750</td>
  <td>1462</td>
  <td>1340</td>
 </tr>
 <tr align="right">
  <td>150</td>
  <td>149</td>
  <td>11175</td>
  <td>1840</td>
  <td>1760</td>
 </tr>
 <tr align="right">
  <td>175</td>
  <td>174</td>
  <td>15225</td>
  <td>2152</td>
  <td>2230</td>
 </tr>
 <tr align="right">
  <td>200</td>
  <td>199</td>
  <td>19900</td>
  <td>2560</td>
  <td>2750</td>
 </tr>
 <tr align="right">
  <td>250</td>
  <td>249</td>
  <td>31125</td>
  <td>3330</td>
  <td>3940</td>
 </tr>
 <tr align="right">
  <td>300</td>
  <td>299</td>
  <td>44850</td>
  <td>4150</td>
  <td>5330</td>
 </tr>
 <tr align="right">
  <td>400</td>
  <td>399</td>
  <td>79800</td>
  <td>5940</td>
  <td>8710</td>
 </tr>
 <tr align="right">
  <td>500</td>
  <td>499</td>
  <td>124750</td>
  <td>7930</td>
  <td>12890</td>
 </tr>
</table>

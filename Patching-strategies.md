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
* Full instant patching (one patch for every version to any other version)
* Major/minor patching
  * every 10th version is a "major" version
  * you can instant patch from any major version to any other major version
  * all versions between two major versions are "minor" versions
  * minor versions can only be instant-patched between two major versions

# Number crunching

## How many patches does the client need?

With **instant patching** you always need **exactly 1 patch**.

With **incremental patching** the client needs to apply **every patch** between version X to version Y.
Examples:
* To patch from version 14 to 15 you need to apply 1 patch.
* To patch from version 14 to 36 you need to apply 22 patches.


The most interesting case is **major/minor patching**. This needs a **maximum of 3 patches** in any case! Furthermore as long as you stay closely near the current patch you usually need only 1 patch, sometimes 2 patches. 3 patches are only required in cases where you make versions bumps where you skip more than 2 major versions.

Let's see an example with a major version for every 10th patch.
* To upgrade to any version until the next major patch you need only 1 patch
  * i.e. from version 1-9 to 10 there is always a direct patch to version 10
* To upgrade to any minor version after the next major version you need exactly 2 patches.
  * i.e. from version 1-9 to any version 11-19 you first patch to version 10 and then directly to the next minor patch.
* To upgrade from any version to minor versions with more than 1 major version difference you need exactly 3 patches
  * i.e. to patch from version 1-9 to 91-99 you first you patch to version 10. Then you can patch from version 10 to 90 directly. From there you can directly patch to version 91-99.

## How many patches does the server create?

### Theory
**If you are not interested in computational theory, you can also just look up the numbers in the next section.**

If we abstract from some specialties like the first version not requiring a patch, we can calculate the upper bound (and as you will see it's very near the real numbers).

| Strategy | Complexity Class |
| --- | --- |
| Incremental | ![O(n)](https://latex.codecogs.com/gif.latex?\mathcal&space;O(n)) |
| Instant | ![O((n²-n)/2)](https://latex.codecogs.com/gif.latex?\mathcal&space;O(\frac{n^{2}-n}{2})) |
| Major/minor* <br>_every 10th versions major_ | ![O((n²/100+10,9n)/2)](https://latex.codecogs.com/gif.latex?\mathcal&space;O(\frac{\frac{n^{2}}{100}+10,9n}{2})) |
| Major/minor** <br>_every 5th versions major_ | ![O((n²/25+5,8n)/2)](https://latex.codecogs.com/gif.latex?\mathcal&space;O(\frac{\frac{n^{2}}{25}&plus;5,8n}{2})) |

#### *Major / minor strategy explained (major every 10th version)
Weird? Ok, let me explain. The major/minor patching is splitted in a combination of 2 instant patching steps: instant patching of each major version and instant patching between the minor versions between two major versions.

Let's analyze the variation with major versions every 10th version.
Calculations of the major versions first:
Instead of instant patching n versions, you need to instant patch only every 10th version, so it's ![O(((n/10)²-n/10)/2)](https://latex.codecogs.com/gif.latex?\mathcal&space;O(\frac{(\frac{n}{10})^{2}-\frac{n}{10}}{2})) patches between the major versions.

Now we need to add the patches of the minor versions. Within 2 major versions you have 11 versions in total (9 minor versions between them). So for each major version (which are ![n/10](https://latex.codecogs.com/gif.latex?\frac{n}{10}) in total) you get additional ![(11*10)/2](https://latex.codecogs.com/gif.latex?\frac{11*10}{2}=\frac{110}{2}) patches per major version.

So it adds up to ![full equation](https://latex.codecogs.com/gif.latex?\mathcal&space;O(\frac{(\frac{n}{10})^{2}-\frac{n}{10}&plus;110*\frac{n}{10}}{2})&space;=&space;\mathcal&space;O(\frac{(\frac{n}{10})^{2}+10,9n}{2})=\mathcal&space;O(\frac{\frac{n^{2}}{100}+10,9n}{2})) patches in total.
<br><br>

#### **Major / minor strategy explained (major every 5th version)
Let's do the same thing with a major version every 5 patches. That gives us ![O(((n/5)²-n/5)/2)](https://latex.codecogs.com/gif.latex?\mathcal&space;O(\frac{(\frac{n}{5})^{2}-\frac{n}{5}}{2})) patches between the major versions. That is a lot more compared to the previous variation. But now you need less patches between the minor versions: ![(6*5)/2](https://latex.codecogs.com/gif.latex?\frac{6*5}{2}=\frac{30}{2}) patches per major version.

This time it adds up to ![full equation](https://latex.codecogs.com/gif.latex?\mathcal&space;O(\frac{(\frac{n}{5})^{2}-\frac{n}{5}&plus;30*\frac{n}{5}}{2})&space;=&space;\mathcal&space;O(\frac{(\frac{n}{5})^{2}&plus;5,8n}{2})=\mathcal&space;O(\frac{\frac{n^{2}}{25}&plus;5,8n}{2})) patches in total.

<br>

### Raw numbers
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
  <td>1</td>
  <td>1</td>
 </tr>
 <tr align="right">
  <td>3</td>
  <td>2</td>
  <td>3</td>
  <td>3</td>
  <td>3</td>
 </tr>
 <tr align="right">
  <td>4</td>
  <td>3</td>
  <td>6</td>
  <td>6</td>
  <td>6</td>
 </tr>
 <tr align="right">
  <td>5</td>
  <td>4</td>
  <td>10</td>
  <td>10</td>
  <td>10</td>
 </tr>
 <tr align="right">
  <td>6</td>
  <td>5</td>
  <td>15</td>
  <td>15</td>
  <td>11</td>
 </tr>
 <tr align="right">
  <td>7</td>
  <td>6</td>
  <td>21</td>
  <td>21</td>
  <td>13</td>
 </tr>
 <tr align="right">
  <td>8</td>
  <td>7</td>
  <td>28</td>
  <td>28</td>
  <td>16</td>
 </tr>
 <tr align="right">
  <td>9</td>
  <td>8</td>
  <td>36</td>
  <td>36</td>
  <td>20</td>
 </tr>
 <tr align="right">
  <td>10</td>
  <td>9</td>
  <td>45</td>
  <td>45</td>
  <td>26</td>
 </tr>
 <tr align="right">
  <td>11</td>
  <td>10</td>
  <td>55</td>
  <td>46</td>
  <td>27</td>
 </tr>
 <tr align="right">
  <td>12</td>
  <td>11</td>
  <td>66</td>
  <td>48</td>
  <td>29</td>
 </tr>
 <tr align="right">
  <td>13</td>
  <td>12</td>
  <td>78</td>
  <td>51</td>
  <td>32</td>
 </tr>
 <tr align="right">
  <td>14</td>
  <td>13</td>
  <td>91</td>
  <td>55</td>
  <td>36</td>
 </tr>
 <tr align="right">
  <td>15</td>
  <td>14</td>
  <td>105</td>
  <td>60</td>
  <td>43</td>
 </tr>
 <tr align="right">
  <td>20</td>
  <td>19</td>
  <td>190</td>
  <td>101</td>
  <td>61</td>
 </tr>
 <tr align="right">
  <td>25</td>
  <td>24</td>
  <td>300</td>
  <td>116</td>
  <td>80</td>
 </tr>
 <tr align="right">
  <td>30</td>
  <td>29</td>
  <td>435</td>
  <td>158</td>
  <td>100</td>
 </tr>
 <tr align="right">
  <td>40</td>
  <td>39</td>
  <td>780</td>
  <td>216</td>
  <td>143</td>
 </tr>
 <tr align="right">
  <td>50</td>
  <td>49</td>
  <td>1225</td>
  <td>275</td>
  <td>190</td>
 </tr>
 <tr align="right">
  <td>75</td>
  <td>74</td>
  <td>2775</td>
  <td>411</td>
  <td>325</td>
 </tr>
 <tr align="right">
  <td>100</td>
  <td>99</td>
  <td>4950</td>
  <td>585</td>
  <td>485</td>
 </tr>
 <tr align="right">
  <td>125</td>
  <td>124</td>
  <td>7750</td>
  <td>731</td>
  <td>670</td>
 </tr>
 <tr align="right">
  <td>150</td>
  <td>149</td>
  <td>11175</td>
  <td>920</td>
  <td>880</td>
 </tr>
 <tr align="right">
  <td>175</td>
  <td>174</td>
  <td>15225</td>
  <td>1076</td>
  <td>1115</td>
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
  <td>1280</td>
  <td>1375</td>
 </tr>
 <tr align="right">
  <td>300</td>
  <td>299</td>
  <td>44850</td>
  <td>2075</td>
  <td>2665</td>
 </tr>
 <tr align="right">
  <td>400</td>
  <td>399</td>
  <td>79800</td>
  <td>2970</td>
  <td>4355</td>
 </tr>
 <tr align="right">
  <td>500</td>
  <td>499</td>
  <td>124750</td>
  <td>3965</td>
  <td>6445</td>
 </tr>
</table>

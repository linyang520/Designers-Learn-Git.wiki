1.丢弃小数部分,保留整数部分
parseInt(5/2)

2.向上取整,有小数就整数部分加1

Math.ceil(5/2)

3,四舍五入.

Math.round(5/2)

4,向下取整

Math.floor(5/2)

Math 对象的方法
 

<table>
<tbody>
<tr><th>方法</th><th>描述</th></tr>
<tr>
<td>abs(x)</td>
<td>返回数的绝对值</td>


</tr>
<tr>
<td>acos(x)</td>
<td>返回数的反余弦值</td>


</tr>
<tr>
<td>asin(x)</td>
<td>返回数的反正弦值</td>


</tr>
<tr>
<td>atan(x)</td>
<td>以介于 -PI/2 与 PI/2 弧度之间的数值来返回 x 的反正切值</td>


</tr>
<tr>
<td>atan2(y,x)</td>
<td>返回从 x 轴到点 (x,y) 的角度（介于 -PI/2 与 PI/2 弧度之间）</td>


</tr>
<tr>
<td>ceil(x)</td>
<td>对一个数进行上舍入。</td>


</tr>
<tr>
<td>cos(x)</td>
<td>返回数的余弦</td>


</tr>
<tr>
<td>exp(x)</td>
<td>返回 e 的指数。</td>


</tr>
<tr>
<td>floor(x)</td>
<td>对一个数进行下舍入。</td>


</tr>
<tr>
<td>log(x)</td>
<td>返回数的自然对数（底为e）</td>


</tr>
<tr>
<td>max(x,y)</td>
<td>返回 x 和 y 中的最高值</td>


</tr>
<tr>
<td>min(x,y)</td>
<td>返回 x 和 y 中的最低值</td>


</tr>
<tr>
<td>pow(x,y)</td>
<td>返回 x 的 y 次幂</td>


</tr>
<tr>
<td>random()</td>
<td>返回 0 ~ 1 之间的随机数</td>


</tr>
<tr>
<td>round(x)</td>
<td>把一个数四舍五入为最接近的整数</td>


</tr>
<tr>
<td>sin(x)</td>
<td>返回数的正弦</td>


</tr>
<tr>
<td>sqrt(x)</td>
<td>返回数的平方根</td>


</tr>
<tr>
<td>tan(x)</td>
<td>返回一个角的正切</td>


</tr>
<tr>
<td>toSource()</td>
<td>代表对象的源代码</td>


</tr>
<tr>
<td>valueOf()</td>
<td>返回一个 Math 对象的原始值</td>


</tr>


</tbody>

</table>
 

 

js 四舍五入函数 toFixed（），里面的参数 就是保留小数的位数。

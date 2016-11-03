# 1.1获得符合规则的键名列表
keys pattern

<table>
    <tr>
        <td>符号</td>
        <td>含义</td>
    </tr>
    <tr>
        <td>?</td>
        <td>匹配一个字符</td>
    </tr>
    <tr>
        <td>*</td>
        <td>匹配任意个（包括0个字符）</td>
    </tr>
    <tr>
        <td>[]</td>
        <td>匹配括号间的任一字符，可以使用"-"符号表示一个范围，如a[b-d]可以匹配"ab","ac"和"ad"</td>
    </tr>
    <tr>
        <td>\x</td>
        <td>匹配字符x,用于转义符号。如要匹配"?"就需要使用\?</td>
    </tr>
</table>

# 1.2判断一个键是否存在
exists key
# 1.3删除键
del key<br />
 技巧：DEL 命令的参数不支持通配符，但我们可以结合Linux的管道和xargs命令自己实现删除所有符合规则的键。比如要删除所有已"user:"开头的键，就可以执行redis-cli KYES "user:*"|xargs redis-cli DEL 另外由于DEL命令支持多个键作为参数，所以还可以执行redis-cli DEL 'redis-cli KEYS "user:*"'来达到同样的效果，但是性能更好
# 1.4获得键值的数据类型
type key

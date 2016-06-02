# jQuery
### Basic CSS selector 

| Selector | Description   |  
|----------|:-------------:|
| E F      | descendants   | 
| E > F    | direct child  |   
| E + F    | direct next sibling |
| E ~ F    | next siblings |
| E[A]     | has attribute A of any value |
| E[A^V]   | start with V |
| E[A$=V]  | end with V   |
| E[A!=V]  | not equal to V, or not have attribute A |  
| E[A*=V]  | contains V |

### Position filter

| Selector             | Description   |  
|----------------------|:-------------:|
| :first               |  first match  |
| :last                |  last match   |
| :first-child         |  first child match |
| :last-child          |  last child match |
| :only-child          |  no sibling element, [example](https://jsfiddle.net/sunmingtao/f5nou76g/) | 
| :nth-child(n)        |  nth child  |
| :nth-child(even|odd) | even odd child |
| :nth-child(Xn+Y)     | every X element + Y [example](https://jsfiddle.net/sunmingtao/we7mp0ye/)|
| :even                | even element |
| :odd                 | odd element  |
| :eq(n)               | nth element (starting with 0)  [example](https://jsfiddle.net/sunmingtao/gcy4a55u/)|
| :gt(n)               | after nth element [example](https://jsfiddle.net/sunmingtao/gcy4a55u/)|
| :lt(n)               | before nth element [example](https://jsfiddle.net/sunmingtao/gcy4a55u/)|

### Custom filter
    :button :checkbox :checked :disabled :enabled :file :hidden :image :input :password :radio :reset :selected :submit :visible

| Selector             | Description   |  
|----------------------|:-------------:|
| :animated            |  ?  |
| :contains('food')    | element contains the text food   |
| :has(selector)       | element contains at least one element that matches the specified selector |
| :header              | \<h1\> - \<h6\> |
| :not(selector)       | negates |
| :parent              | element that has children (including text), but not empty elements |
| :text                | input[type=text] |

### Wrapped element set methods

    toArray(), get(n), first(), last(), eq(n), index(element)

Ready handler

    $(function($){
        alert('$ = ' + $);
    });

Loop through an array

    $.each([2,3], function( index, value ) {
        console.log(index + ":" + value);  
    });


# Java
### Json
    //Json string to List
    List<Employee> list = new ObjectMapper().readValue(jsonString, TypeFactory.defaultInstance().constructCollectionType(List.class, Employee.class));
    //JSON string to Object
    Staff obj = new ObjectMapper().readValue(jsonInString, Staff.class);
    //Object to JSON
    new ObjectMapper().valueToTree(object);
### immutable map

    private ImmutableMap<Integer, String> immutableMap = ImmutableMap.<Integer, String>builder()
            .put(1, "Dog")
            .put(2, "Cat")
            .build();

### http async call

    <dependency>
        <groupId>com.ning</groupId>
        <artifactId>async-http-client</artifactId>
        <version>1.9.8</version>
    </dependency>

    AsyncHttpClient asyncHttpClient = new AsyncHttpClient();
    Future<Response> f = asyncHttpClient.prepareGet(url).execute();

### Sets
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
        <version>19.0</version>
    </dependency>
   
Sets.difference(...)

### assertThat
    import static org.hamcrest.CoreMatchers.*;
    import static org.junit.Assert.*;
    
    assertThat(actualValue, is("expectedValue"));
    
### Restful
    //Call a restful service
    String str = new RestTemplate().getForObject(Uri, String.class);

### FastDateFormat/SimpleDateFormat(Not thread safe)
| Parameter| Explanation               |  
|----------|:-------------------------:|
|yy	   |Year                       |
|MM	   |Month (01-12; JAN = 01).   |
|MMM	   |Abbreviated name of month. |
|dd	   |Day of month (1-31).       |
|hh	   |Hour of day (1-12).        |
|HH	   |Hour of day (0-23).        |
|mm	   |Minute (0-59).             |
|ss	   |Second (0-59).             |

# SQL
## Oracle
    select TO_DATE('1981-08-20, 18:00:00', 'yyyy-mm-dd, HH24:mi:ss') from dual;
    select TO_CHAR(SYSDATE, 'yyyy-mm-dd, HH24:mi:ss') from dual;
epoch milliseconds
    
    select (sysdate - TO_DATE('1970-01-01 00:00:00', 'yyyy-mm-dd hh24:mi:ss'))*1000*24*60*60 from dual;

| Parameter| Explanation                                                 |  
|----------|:-----------------------------------------------------------:|
|yy	   |Year                                                         |
|YYYY	   |4-digit year                                                 |
|MM	   |Month (01-12; JAN = 01).                                     |
|MON	   |Abbreviated name of month.                                   |
|MONTH	   |Name of month, padded with blanks to length of 9 characters. |
|DD	   |Day of month (1-31).                                         |
|HH	   |Hour of day (1-12).                                          |
|HH12	   |Hour of day (1-12).                                          |
|HH24	   |Hour of day (0-23).                                          |
|MI	   |Minute (0-59).                                               |
|SS	   |Second (0-59).                                               |

# Linux/Unix command
| Command        | Description                             |  
|----------------|:---------------------------------------:|
|Ctrl+a	         | Go to start of a line                   |
|Ctrl+e	         | Go to end of a line                     |
|Ctrl+k	         | Delete rest of line                     |
|Ctrl+w	         | Delete a word                           |
|Ctrl+x	         | Delete a line                           |
|sudo -i         | Become root user                        |
|mv a.txt b txt	 | rename a.txt to b.txt                   |
|lpr a.txt 	 | Print out a.txt                         |
|lpstat -p	 | Check available printers                |
|ls -ail	 | list all files (including hidden files) (a), inode (i), and permission (l) |
|rm -rf folder	 | delete folder and all its contents      |	 
|sudo chown newowner file | change owner                   |
|sudo chmod 755 file | change permission [775 explain](https://www.maketecheasier.com/file-permissions-what-does-chmod-777-means/)|
|groups           | which group you belong to   |
|whoami           | current user |
|echo "hello world" > a.txt | easiest way to create a file | 

Copy from remote server to local current folder (recursive and forceful)
    
    scp -rf msun@hammer:/export/home/msun/ .

Find .svn directory (-type d), then remove them and all their contents. Not sure what {} \ is for
    
    find . -type d -name .svn -exec rm -rf {} \;

Find msun directory (-type d), search text 'sunmingtao' recursively (-r) in the msun folder

    find . -type d -name msun -exec grep -r 'sunmingtao' {} \;

search text 'SUNMINGTAO' (case insensitive -i) in folder msun recursively (-r) 

    grep -ir 'SUNMINGTAO' msun

# Groovy
### Loop through map list
    map.each { id, value ->
      println id +" "+value
    }
    list.each {
      println it
    }

### Transform collection
    def listAfterTransform = list.collect {
        it + "yes"       
    }

### SQL
    import groovy.sql.Sql;
    Sql sql = Sql.newInstance(dbUrl, dbUser, dbPassword, "oracle.jdbc.OracleDriver")
    def param = []
    param.push('abc')
    sql.eachRow(SQL_STR, param) { row ->
        println row.col1 + " " + row.col2          
    }

# VI

| Command        | Description              |  
|----------------|:------------------------:|
|Ctrl+a	         | Go to start of a line    |
|dd              | Delete a line            |
|dw	         | Delete a word            |
|0               | Beginning of a line      |
|$	         | End of a line            |
|A	         | End of a line and insert |
|w	         | move forward a word      |
|b	         | move backward a word     |

#Intellij

| Command        | Description              |  
|----------------|:------------------------:|
|Command+Alt+T   | Wrap try catch           |

[[Vi help|VI]]
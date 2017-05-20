As you know, in WooCommerce Restful API V2, meta value can be in many different types, string, List<string> or others, It's very difficult to deserialize the json string into a correct object with all information, currently in WooCommerce.NET, all meta value type is default to object.

The following steps will show your how to deserialize meta value in correct object:

### 1. Follow the page below to use JSON.NET in your project.

    [How to use JSON.NET in WooCommerce.NET](https://github.com/XiaoFaye/WooCommerce.NET/wiki/How-to-use-JSON.NET-in-WooCommerce.NET)

### 2. Now try to deserialize a json string with customized meta value type, you can see it will be deserialize into a JObject or JArray. It's difficult to get the information we want.

![image](https://cloud.githubusercontent.com/assets/6334728/26273071/0cc2df5e-3d7c-11e7-9fa6-eb4814f6f4c9.png)

By looking into the meta value json string, you should see the data type should be **List<Dictionary<string, string>>**.

![image](https://cloud.githubusercontent.com/assets/6334728/26273100/a32f4b44-3d7c-11e7-982e-dd5ba9c41a50.png)

### 3. Define a MetaValueProcessor for V2 WCObject.

```
object ProcessMetaValue(string parentTypeName, object value)
        {
            if (value != null && value.GetType().FullName.StartsWith("Newtonsoft.Json"))
            {
                if (value.GetType().FullName.EndsWith("JArray"))
                {
                    JArray ja = (JArray)Convert.ChangeType(value, typeof(JArray));
                    if (ja.HasValues)
                    {
                        try
                        {
                            return ja.ToObject<List<Dictionary<string, string>>>();
                        }
                        catch { }

                        return value;
                    }
                    else
                        return null;
                }
                else if (value.GetType().FullName.EndsWith("JObject"))
                {
                    JObject jo = (JObject)Convert.ChangeType(value, typeof(JObject));

                    if (jo.HasValues)
                    {
                        return jo.ToObject<ComplicatedMeta>();
                    }
                    else
                        return null;
                }
                else
                    return value;
            }
            else
                return value;
        }
```
`WCObject.MetaValueProcessor = ProcessMetaValue;`

### 4. Now, try to get the meta value again.

![image](https://cloud.githubusercontent.com/assets/6334728/26273124/5044ef78-3d7d-11e7-9885-b56cabd2887a.png)

You can see the meta value has been deserialized into a correct data type, with all information.

### 5. In MetaValueProcessor, you can use the parentTypeName to check which object are the meta values come from, Product, Coupon or Order.

![image](https://cloud.githubusercontent.com/assets/6334728/26273159/22f475b0-3d7e-11e7-88bd-7e1176eea166.png)

### 6. You can even define a class for complicated meta value as below:

![image](https://cloud.githubusercontent.com/assets/6334728/26273188/9e058190-3d7e-11e7-99d7-a2b99051f476.png)

![image](https://cloud.githubusercontent.com/assets/6334728/26273192/c593463e-3d7e-11e7-9fed-6fac7783eb2e.png)

And use it in MetaValueProcessor:

![image](https://cloud.githubusercontent.com/assets/6334728/26273212/0abcf886-3d7f-11e7-83f4-312c10ffb084.png)

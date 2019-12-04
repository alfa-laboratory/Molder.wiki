<a name='assembly'></a>
## AlfaBank.AFT.Core.Library.Common

Документация по  списку существующих шагов типа **Common.Steps**

- ### Шаги отладки 
    - [DisplayVariableType(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-DisplayVariableType-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.DisplayVariableType(System.String)')
    - [DisplayVariableValue(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-DisplayVariableValue-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.DisplayVariableValue(System.String)')
    - [WaitForSeconds(seconds)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-WaitForSeconds-System-Int32- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.WaitForSeconds(System.Int32)')
- ### Шаги работы с файлами
  - [CreateEmptyFile(filename)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CreateEmptyFile-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CreateEmptyFile(System.String)')
  - [CreateFile(filename,content)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CreateFile-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CreateFile(System.String,System.String)')
- ### Шаги взаимодействия с переменными
    - [DeleteVariable(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-DeleteVariable-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.DeleteVariable(System.String)')
    - [EmtpyVariable(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-EmtpyVariable-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.EmtpyVariable(System.String)')
    - [StoreVariableValueToVariable(varName,newVarName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreVariableValueToVariable-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreVariableValueToVariable(System.String,System.String)')
- ### Шаги шифрования
  - [EncodeText(salt,text)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-EncodeText-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.EncodeText(System.String,System.String)')
  - [StoreAsVariableEncriptedString(text,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableEncriptedString-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableEncriptedString(System.String,System.String)')
- ### Шаги работы с датой/временем
  - [StoreAsVariableCurrentDate(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentDate-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableCurrentDate(System.String)')
  - [StoreAsVariableCurrentDateTime(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentDateTime-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableCurrentDateTime(System.String)')
  - [StoreAsVariableCurrentDateWithFormat(format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentDateWithFormat-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableCurrentDateWithFormat(System.String,System.String)')
  - [StoreAsVariableCurrentTime(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentTime-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableCurrentTime(System.String)')
  - [StoreAsVariableDate(day,month,year,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDate-System-Int32,System-Int32,System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableDate(System.Int32,System.Int32,System.Int32,System.String)')
  - [StoreAsVariableDateTime(day,month,year,hours,minutes,seconds,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDateTime-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableDateTime(System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.String)')
  - [StoreAsVariableDateTimeWithFormat(day,month,year,hours,minutes,seconds,format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDateTimeWithFormat-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableDateTimeWithFormat(System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.String,System.String)')
  - [StoreAsVariableDateWithFormat(day,month,year,format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDateWithFormat-System-Int32,System-Int32,System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableDateWithFormat(System.Int32,System.Int32,System.Int32,System.String,System.String)')
  - [StoreAsVariableFutureDateTimeWithDifference(year,month,day,format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableFutureDateTimeWithDifference-System-Int32,System-Int32,System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableFutureDateTimeWithDifference(System.Int32,System.Int32,System.Int32,System.String,System.String)')
  - [StoreAsVariableOtherDateTime(day,month,year,hours,minutes,seconds,milliseconds,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableOtherDateTime-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableOtherDateTime(System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.String)')
  - [StoreAsVariableOtherDateTimeWithFormat(day,month,year,hours,minutes,seconds,milliseconds,format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableOtherDateTimeWithFormat-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableOtherDateTimeWithFormat(System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.Int32,System.String,System.String)')
  - [StoreAsVariablePastDateTimeWithDifference(year,month,day,format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariablePastDateTimeWithDifference-System-Int32,System-Int32,System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariablePastDateTimeWithDifference(System.Int32,System.Int32,System.Int32,System.String,System.String)')
  - [StoreAsVariableTime(hours,minutes,seconds,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTime-System-Int32,System-Int32,System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableTime(System.Int32,System.Int32,System.Int32,System.String)')
  - [StoreAsVariableTimeLong(hours,minutes,seconds,milliseconds,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTimeLong-System-Int32,System-Int32,System-Int32,System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableTimeLong(System.Int32,System.Int32,System.Int32,System.Int32,System.String)')
  - [StoreAsVariableTimeLongWithFormat(hours,minutes,seconds,milliseconds,format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTimeLongWithFormat-System-Int32,System-Int32,System-Int32,System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableTimeLongWithFormat(System.Int32,System.Int32,System.Int32,System.Int32,System.String,System.String)')
  - [StoreAsVariableTimeWithFormat(hours,minutes,seconds,format,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTimeWithFormat-System-Int32,System-Int32,System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableTimeWithFormat(System.Int32,System.Int32,System.Int32,System.String,System.String)')
- ### Шаги для работы со строками/числами/uuid/xml
  - [StoreAsVariableString(text,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableString-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableString(System.String,System.String)')
  - [StoreAsVariableStringFormat(varName,text,newVarName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableStringFormat-System-String,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableStringFormat(System.String,System.String,System.String)')
  - [StoreAsVariableText(varName,text)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableText-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableText(System.String,System.String)')
  - [StoreAsVariableXmlFromText(varName,xml)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableXmlFromText-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableXmlFromText(System.String,System.String)')
  - [StoreAsVariableNumber(varName,number)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableNumber-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableNumber(System.String,System.String)')
  - [StoreAsVariableUuid(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableUuid-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableUuid(System.String)')
- ### Шаги для генерации рандомных данных
  - [StoreAsVariableRandomChar(len,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomChar-System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableRandomChar(System.Int32,System.String)')
  - [StoreAsVariableRandomCharWithPrefix(len,prefix,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomCharWithPrefix-System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableRandomCharWithPrefix(System.Int32,System.String,System.String)')
  - [StoreAsVariableRandomNumber(len,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomNumber-System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableRandomNumber(System.Int32,System.String)')
  - [StoreAsVariableRandomNumberWithPrefix(len,prefix,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomNumberWithPrefix-System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableRandomNumberWithPrefix(System.Int32,System.String,System.String)')
  - [StoreAsVariableRandomPhone(mask,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomPhone-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableRandomPhone(System.String,System.String)')
  - [StoreAsVariableRandomString(len,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomString-System-Int32,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableRandomString(System.Int32,System.String)')
  - [StoreAsVariableRandomStringWithPrefix(len,prefix,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomStringWithPrefix-System-Int32,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreAsVariableRandomStringWithPrefix(System.Int32,System.String,System.String)')
- ### Шаги для создания Credentials
 - [StoreCredentialsForHostToVariable(host,authType,domain,username,password,varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreCredentialsForHostToVariable-System-String,AlfaBank-AFT-Core-Infrastructure-Common-AuthType,System-String,System-String,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreCredentialsForHostToVariable(System.String,AlfaBank.AFT.Core.Infrastructure.Common.AuthType,System.String,System.String,System.String,System.String)')  
- ### Шаги для работы с массивами
  - [StoreVariableValueToArrayVariable(varName,chars,newVarName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreVariableValueToArrayVariable-System-String,System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.StoreVariableValueToArrayVariable(System.String,System.String,System.String)')
- ### Шаги проверок
  - [CheckVariableAreContains(varName1,varName2)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableAreContains-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableAreContains(System.String,System.String)')
  - [CheckVariableAreNotContains(varName1,varName2)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableAreNotContains-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableAreNotContains(System.String,System.String)')
  - [CheckVariableContains(varName,expected)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableContains-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableContains(System.String,System.String)')
  - [CheckVariableEndsWith(varName,expected)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableEndsWith-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableEndsWith(System.String,System.String)')
  - [CheckVariableEquals(varName,expected)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableEquals-System-String,System-Object- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableEquals(System.String,System.Object)')
  - [CheckVariableIsEmpty(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsEmpty-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableIsEmpty(System.String)')
  - [CheckVariableIsNotEmpty(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsNotEmpty-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableIsNotEmpty(System.String)')
  - [CheckVariableIsNotNull(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsNotNull-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableIsNotNull(System.String)')
  - [CheckVariableIsNull(varName)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsNull-System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableIsNull(System.String)')
  - [CheckVariableNotContains(varName,expected)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableNotContains-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableNotContains(System.String,System.String)')
  - [CheckVariableNotEquals(varName,expected)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableNotEquals-System-String,System-Object- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableNotEquals(System.String,System.Object)')
  - [CheckVariableStartsWith(varName,expected)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableStartsWith-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariableStartsWith(System.String,System.String)')
  - [CheckVariablesAreEqual(varName1,varName2)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariablesAreEqual-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariablesAreEqual(System.String,System.String)')
  - [CheckVariablesAreNotEqual(varName1,varName2)](#M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariablesAreNotEqual-System-String,System-String- 'AlfaBank.AFT.Core.Library.Common.CommonSteps.CheckVariablesAreNotEqual(System.String,System.String)')


# AlfaBank.AFT.Core.Library.Common

##### Summary

### Общие шаги для генерации данных, работы с переменными, отладки.

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableAreContains-System-String,System-String-'></a>
## CheckVariableAreContains(varName1,varName2) `method`

##### Summary

Шаг проверки того, что значение одной переменной содержит значение другой переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName1 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 1. |
| varName2 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 2. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableAreNotContains-System-String,System-String-'></a>
### CheckVariableAreNotContains(varName1,varName2) `method`

##### Summary

Шаг проверки того, что значение одной переменной не содержит значение другой переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName1 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 1. |
| varName2 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 2. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableContains-System-String,System-String-'></a>
### CheckVariableContains(varName,expected) `method`

##### Summary

Шаг проверки того, что значение переменной содержит строку.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| expected | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Expected значение. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableEndsWith-System-String,System-String-'></a>
### CheckVariableEndsWith(varName,expected) `method`

##### Summary

Шаг проверки того, что значение переменной закачивается строкой.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| expected | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Expected значение. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableEquals-System-String,System-Object-'></a>
### CheckVariableEquals(varName,expected) `method`

##### Summary

Шаг проверки, что значение переменной равно переданному объекту.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| expected | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Expected значение. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsEmpty-System-String-'></a>
### CheckVariableIsEmpty(varName) `method`

##### Summary

Шаг проверки, что значение переменной  является пустой строкой.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsNotEmpty-System-String-'></a>
### CheckVariableIsNotEmpty(varName) `method`

##### Summary

Шаг проверки, что значение переменной не является пустой строкой.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsNotNull-System-String-'></a>
### CheckVariableIsNotNull(varName) `method`

##### Summary

Шаг проверки, что значение переменной не является NULL.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableIsNull-System-String-'></a>
### CheckVariableIsNull(varName) `method`

##### Summary

Шаг проверки, что значение переменной является NULL.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableNotContains-System-String,System-String-'></a>
### CheckVariableNotContains(varName,expected) `method`

##### Summary

Шаг проверки того, что значение переменной не содержит строку.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| expected | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Expected значение. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableNotEquals-System-String,System-Object-'></a>
### CheckVariableNotEquals(varName,expected) `method`

##### Summary

Шаг проверки, что значение переменной не равно переданному объекту.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| expected | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Expected значение. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariableStartsWith-System-String,System-String-'></a>
### CheckVariableStartsWith(varName,expected) `method`

##### Summary

Шаг проверки того, что значение переменной начинается со строки.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| expected | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Expected значение. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariablesAreEqual-System-String,System-String-'></a>
### CheckVariablesAreEqual(varName1,varName2) `method`

##### Summary

Шаг проверки того, что значение одной переменной равно значению другой переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName1 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 1. |
| varName2 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 2. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CheckVariablesAreNotEqual-System-String,System-String-'></a>
### CheckVariablesAreNotEqual(varName1,varName2) `method`

##### Summary

Шаг проверки того, что значение одной переменной не равно значению другой переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName1 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 1. |
| varName2 | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная 2. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CreateEmptyFile-System-String-'></a>
### CreateEmptyFile(filename) `method`

##### Summary

Шаг для создания пустого текстового файла.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Имя файла с расширением. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-CreateFile-System-String,System-String-'></a>
### CreateFile(filename,content) `method`

##### Summary

Шаг для создания пустого текстового файла.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filename | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Имя файла с расширением. |
| content | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Содержимое текстового файла. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-DeleteVariable-System-String-'></a>
### DeleteVariable(varName) `method`

##### Summary

Шаг для удаления переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-DisplayVariableType-System-String-'></a>
### DisplayVariableType(varName) `method`

##### Summary

Шаг для отображения типа значения в переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-DisplayVariableValue-System-String-'></a>
### DisplayVariableValue(varName) `method`

##### Summary

Шаг для отображения значения переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-EmtpyVariable-System-String-'></a>
### EmtpyVariable(varName) `method`

##### Summary

Шаг для очистки значения переменной.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-EncodeText-System-String,System-String-'></a>
### EncodeText(salt,text) `method`

##### Summary

Шаг для шифрования текста с открытым ключем.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| salt | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Ключ шифрования. |
| text | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Текст для защифровки. |

##### Summary

Шаг для отображения типа значения в переменной.

##### Parameters

This method has no parameters.

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentDate-System-String-'></a>
### StoreAsVariableCurrentDate(varName) `method`

##### Summary

Шаг для сохранения текущей даты в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentDateTime-System-String-'></a>
### StoreAsVariableCurrentDateTime(varName) `method`

##### Summary

Шаг для сохранения текущей даты и времени в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentDateWithFormat-System-String,System-String-'></a>
### StoreAsVariableCurrentDateWithFormat(format,varName) `method`

##### Summary

Шаг для сохранения текущей даты в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления даты. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableCurrentTime-System-String-'></a>
### StoreAsVariableCurrentTime(varName) `method`

##### Summary

Шаг для сохранения текущего времени в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDate-System-Int32,System-Int32,System-Int32,System-String-'></a>
### StoreAsVariableDate(day,month,year,varName) `method`

##### Summary

Шаг для сохранения даты в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | День. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Месяц. |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Год. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDateTime-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String-'></a>
### StoreAsVariableDateTime(day,month,year,hours,minutes,seconds,varName) `method`

##### Summary

Шаг для сохранения даты и времени в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | День. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Месяц. |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Год. |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDateTimeWithFormat-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String,System-String-'></a>
### StoreAsVariableDateTimeWithFormat(day,month,year,hours,minutes,seconds,format,varName) `method`

##### Summary

Шаг для сохранения даты и времены в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | День. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Месяц. |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Год. |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления даты и времени. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableDateWithFormat-System-Int32,System-Int32,System-Int32,System-String,System-String-'></a>
### StoreAsVariableDateWithFormat(day,month,year,format,varName) `method`

##### Summary

Шаг для сохранения даты в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | День. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Месяц. |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Год. |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления даты. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableEncriptedString-System-String,System-String-'></a>
### StoreAsVariableEncriptedString(text,varName) `method`

##### Summary

Шаг для сохранения зашифрованного значения однострочного текста в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| text | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Зашифрованный текст для сохранения в переменную. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableFutureDateTimeWithDifference-System-Int32,System-Int32,System-Int32,System-String,System-String-'></a>
### StoreAsVariableFutureDateTimeWithDifference(year,month,day,format,varName) `method`

##### Summary

Шаг для сохранения будущей даты, которая отличается от текущей на определенный срок в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Количество лет от текущей даты. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Количество месяцев от текущей даты. |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Количество дней от текущей даты. |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления даты. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableNumber-System-String,System-String-'></a>
### StoreAsVariableNumber(varName,number) `method`

##### Summary

Шаг для сохранения числа в переменную (float, int).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| number | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Число. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableOtherDateTime-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String-'></a>
### StoreAsVariableOtherDateTime(day,month,year,hours,minutes,seconds,milliseconds,varName) `method`

##### Summary

Шаг для сохранения даты и точного времени (с миллисекундами) в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | День. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Месяц. |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Год. |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| milliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Миллисекунды. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableOtherDateTimeWithFormat-System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-Int32,System-String,System-String-'></a>
### StoreAsVariableOtherDateTimeWithFormat(day,month,year,hours,minutes,seconds,milliseconds,format,varName) `method`

##### Summary

Шаг для сохранения даты и точного времени (с миллисекундами) в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | День. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Месяц. |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Год. |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| milliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Миллисекунды. |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления даты и времени. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariablePastDateTimeWithDifference-System-Int32,System-Int32,System-Int32,System-String,System-String-'></a>
### StoreAsVariablePastDateTimeWithDifference(year,month,day,format,varName) `method`

##### Summary

Шаг для сохранения прошедшей даты, которая отличается от текущей на определенный срок в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| year | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Количество лет от текущей даты. |
| month | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Количество месяцев от текущей даты. |
| day | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Количество дней от текущей даты. |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления даты. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomChar-System-Int32,System-String-'></a>
### StoreAsVariableRandomChar(len,varName) `method`

##### Summary

Шаг для добавления случайного набора букв в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| len | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Длина строки. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomCharWithPrefix-System-Int32,System-String,System-String-'></a>
### StoreAsVariableRandomCharWithPrefix(len,prefix,varName) `method`

##### Summary

Шаг для добавления случайного набора букв в переменную, используя конкретный префикс.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| len | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Длина строки. |
| prefix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Префикс. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomNumber-System-Int32,System-String-'></a>
### StoreAsVariableRandomNumber(len,varName) `method`

##### Summary

Шаг для добавления случайного набора цифр в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| len | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Длина строки. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomNumberWithPrefix-System-Int32,System-String,System-String-'></a>
### StoreAsVariableRandomNumberWithPrefix(len,prefix,varName) `method`

##### Summary

Шаг для добавления случайного набора цифр в переменную, ипользуя конкретный префикс.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| len | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Длина строки. |
| prefix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Префикс. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomPhone-System-String,System-String-'></a>
### StoreAsVariableRandomPhone(mask,varName) `method`

##### Summary

Шаг для сохранения случайного номера телефона в переменную, используя конкретный формат.
Пример формата: 7XXXXXXXXX.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mask | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Маска для телефона. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomString-System-Int32,System-String-'></a>
### StoreAsVariableRandomString(len,varName) `method`

##### Summary

Шаг для добавления случайного набора букв и цифр в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| len | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Длина строки. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableRandomStringWithPrefix-System-Int32,System-String,System-String-'></a>
### StoreAsVariableRandomStringWithPrefix(len,prefix,varName) `method`

##### Summary

Шаг для сохранения случанойго набора букв и цифр в переменную, используя конкретный префикс.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| len | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Длина строки. |
| prefix | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Префикс. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableString-System-String,System-String-'></a>
### StoreAsVariableString(text,varName) `method`

##### Summary

Шаг для сохранения значения однострочного текста в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| text | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Текст для сохранения в переменную. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableStringFormat-System-String,System-String,System-String-'></a>
### StoreAsVariableStringFormat(varName,text,newVarName) `method`

##### Summary

Шаг для подстановки значения переменной в текст и сохранения результата в новую переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор исходной переменной. |
| text | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Текст. |
| newVarName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор результирующей переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableText-System-String,System-String-'></a>
### StoreAsVariableText(varName,text) `method`

##### Summary

Шаг для сохранения многострочного текста в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| text | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Текст для сохранения в переменную. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTime-System-Int32,System-Int32,System-Int32,System-String-'></a>
### StoreAsVariableTime(hours,minutes,seconds,varName) `method`

##### Summary

Шаг для сохранения времени в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTimeLong-System-Int32,System-Int32,System-Int32,System-Int32,System-String-'></a>
### StoreAsVariableTimeLong(hours,minutes,seconds,milliseconds,varName) `method`

##### Summary

Шаг для сохранения точного времени в переменную (с миллисекундами).

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| milliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Миллисекунды. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTimeLongWithFormat-System-Int32,System-Int32,System-Int32,System-Int32,System-String,System-String-'></a>
### StoreAsVariableTimeLongWithFormat(hours,minutes,seconds,milliseconds,format,varName) `method`

##### Summary

Шаг для сохранения точного времени (с миллисекундами) в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| milliseconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Миллисекунды. |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления времени. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableTimeWithFormat-System-Int32,System-Int32,System-Int32,System-String,System-String-'></a>
### StoreAsVariableTimeWithFormat(hours,minutes,seconds,format,varName) `method`

##### Summary

Шаг для сохранения времения в переменную, используя конкретный формат.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hours | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Часы. |
| minutes | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Минуты. |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Секунды. |
| format | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Формат представления времени. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableUuid-System-String-'></a>
### StoreAsVariableUuid(varName) `method`

##### Summary

Шаг для сохранения UUID в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreAsVariableXmlFromText-System-String,System-String-'></a>
### StoreAsVariableXmlFromText(varName,xml) `method`

##### Summary

Шаг для сохранения XML документа в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |
| xml | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Текст, представленный в виде XML. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreCredentialsForHostToVariable-System-String,AlfaBank-AFT-Core-Infrastructure-Common-AuthType,System-String,System-String,System-String,System-String-'></a>
### StoreCredentialsForHostToVariable(host,authType,domain,username,password,varName) `method`

##### Summary

Шаг для сохранения Credentials в переменную.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| host | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Хост. |
| authType | [AlfaBank.AFT.Core.Infrastructure.Common.AuthType](#T-AlfaBank-AFT-Core-Infrastructure-Common-AuthType 'AlfaBank.AFT.Core.Infrastructure.Common.AuthType') | Тип авторизации. |
| domain | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Домен. |
| username | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Логин. |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Зашифрованный пароль. |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Идентификатор переменной. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreVariableValueToArrayVariable-System-String,System-String,System-String-'></a>
### StoreVariableValueToArrayVariable(varName,chars,newVarName) `method`

##### Summary

Шаг для преобразования значения одной переменной в массив.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Исходная переменная. |
| chars | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Массив символов-разделителей. |
| newVarName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная-результат. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-StoreVariableValueToVariable-System-String,System-String-'></a>
### StoreVariableValueToVariable(varName,newVarName) `method`

##### Summary

Шаг для сохранения значения одной переменной в другую.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| varName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Исходная переменная. |
| newVarName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Переменная-результат. |

<a name='M-AlfaBank-AFT-Core-Library-Common-CommonSteps-WaitForSeconds-System-Int32-'></a>
### WaitForSeconds(seconds) `method`

##### Summary

Шаг для явного ожидания.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| seconds | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Количество секунд ожидания. |
**1. Extended Enum items:** Enums are handy, but enum item names limitations are not so.
So extension to have additional name for item would be useful. For example:

<div style="background:#ccc; overflow: scroll;">

    Public Enum HmrcXmlType
    
        <ExtendedEnumItem("HMRC-PAYE-RTI-EYU", "Earlier Year Update.")>
        EarlierYearUpdate

        <ExtendedEnumItem("HMRC-PAYE-RTI-EPS", "Employer Payment Summary.")>
        EmployerPaymentSummary

        <ExtendedEnumItem("HMRC-PAYE-RTI-FPS", "Full Payment Submission.")>
        FullPaymentSubmission

        <ExtendedEnumItem("HMRC-PAYE-RTI-NVR", "Nino Verification Request.")>
        NinoVerificationRequest

    End Enum
</div>


So, after applying attribute, Value and Description for enum item can be requested by:

<div style="background:#ccc; overflow: scroll;">

HmrcXmlType.EarlierYearUpdate.Value()<br/>
HmrcXmlType.EarlierYearUpdate.Description()

</div>

**2. checks:** There a really good practice to validate the class or interface
public method parameters before processing them, and stop execution if something look wrong. But with
collections or just because there a lot of different types, writing this checks become boring ... If p Is Not Null
And p.Any() And.. And .. yeah ...
So, the checks:
Compare first line with If block
![a](a)
Or
![b](b)
There more than check for null or emptiness of any type, but few more extension methods.
https://docs.microsoft.com/en-us/visualstudio/code-quality/ca1062?view=vs-2019

**3. Configuration Provider:** just tell it a key and the type of setting and it will read and cast it for you. 
call the .Get(Of DesiredType)(... 
and receive it converted... It also caching previously read settings.

**4. More powerful SmtpClient to send email**: It is a little not so handy to provide host name and port somehow, each time, and then control if it swiched on / of via some configuration. So, it can be done like that:
![c](c)
So,
- You can have more than one smtp server set, switch them on or off with switchOn (under the A letter)
attribute, or get the whole section via Configuration Provider and choose which one you want to use.
- You have list of senders, just give it a name (under B). Also, update the RecipientGroup enum
(\Payroll\Payroll\NHSScotland.Payroll.Utilities.Extensions\Configuration\PredefinedMailNamesAndGroups.vb)
and ... would it be more handy?
- List the group names separated by “,” in groups attribute (letter C), and you can send message to the
desired group. It will make sure that same recipient will lot get same email twice.
- It will do 3 attempts to send message and if all failed, will switch to the next available smtp server. Sure will
not send message twice.
- Also there few overloads of send method now. Example:



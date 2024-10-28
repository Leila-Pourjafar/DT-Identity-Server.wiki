
# **تغییرات مربوط به کلاس های ذیل می باشد .**
1.User
2.UserProfile
3.UserAddress 

## مسیر : 
src\Core\Domain\Features\Identity\Users\

### کانفیگ : 
ارتباط یک به یک کلاس User , UserProfile 
مسیر : 
src\Infrastructure\Persistence\Configurations\Features\Identity\Users\

### تعریف  ComplexType در SharedKernel : 

تعریف دو [ComplexType] جدید در مسیر :src\Core\Domain\SharedKernel :
1.Address
2.PostalCode

***

### فراخوانی و استفاده از کلاس های ایجاد شده : 
src\Presentation\Client\Program.cs

![](![image](https://github.com/user-attachments/assets/cbd0ab96-6cf3-44dd-8f58-572cfbf4788f))

***

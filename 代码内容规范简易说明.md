## 代码规范建议说明

- 书写代码之前需要理清楚此次coding 会修改到哪些部分？需要新增哪些文件？文件名新建/修改 都需要注意采用统一的模式(项目中采用的是前缀尾缀的定义方法)
- 新建 `class` 时需要在上方添加创建人，创建时间的标签，如下：
```
/// <summary>
/// 创建：xb  创建时间：2018/01/25 
/// 站点详情界面对应的上下文
/// </summary>
namespace ServerMonitor.ViewModels
{
    /// <summary>
    /// 创建：xb 创建时间：2018/01/25 修改：xb
    /// </summary>
    public class SiteDetailViewModel
```
- 新建方法Method的时候尽量减少新建 `void` 方法（即尽可能带返回值，可方便后期排错），新建方法的时候需要标识方法的作用，由谁创建的、输入、输出参数以及返回值：
```
        /// <summary>
        /// 根据单个站点ID删除此站点与指定ID联系人的记录   创建: xb
        /// </summary>
        /// <param name="SiteId">特定的站点ID</param>
        /// <param name="ConnectId">联系人ID</param>
        /// <returns>此操作影响的数据行数</returns>
        public int DeleteConnect(int SiteId, int ContactId)
```
- 方法内尽量减少重复代码，观察重复代码是否为可封装代码并将可封装的代码部分进行封装
- 方法中在带有创建自定义变量的地方、引用了其他自定义的函数（或者是算法）的地方以及带有分支循环的代码的地方需要加上注释加以说明
```
        /// <summary>
        /// 根据站点ID获取与站点绑定的联系人集合  创建：sll
        /// </summary>
        /// <param name="siteid">站点ID</param>
        /// <returns>与站点绑定的联系人集合</returns>
        public List<ContactModel> GetContactModelsBySiteId(int siteid)
        {
            List<ContactModel> contactModels = new List<ContactModel>();   //新建一个ContactModel表格用于储存获取到的信息
            IContactSiteDao ISCD = ContactSiteDAOImpl.Instance;    //调用IContactSiteDao里面的接口
            List<SiteContactModel> contactSiteModels = ISCD.GetConnectsBySiteId(siteid);//调用了ContactDAOImpl里面的GetConnectsBySiteId类，该类是通过输入的siteId从ContactSite表里的相对应的ContactId
            /*
             * 遍历所获得的contactSiteModels表里的信息，如果contactSiteModels里的ContactId与Contact表
             * 里的Id相对应，则输出Contact的信息，并加入 List<ContactModel> contactModels
             */
            foreach (SiteContactModel m in contactSiteModels)
            {
                ContactModel CM = GetContactByContactId(m.ContactId);
                contactModels.Add(CM);
            }
            return contactModels;
        }
```
- 变量命名要减少使用单字母或者是无法体现变量含义的命名方式如： `a` `a1`  `abc` 诸如此类的命名
    - 方法名需要体现出方法的作用，应采用驼峰法命名
    - 类的字段和属性的应采用驼峰法命名。在属性的访问器选择需要谨慎
    - 方法体内等局部的变量命名可采用 `_siteAddress` `_listOfContacts`等
   
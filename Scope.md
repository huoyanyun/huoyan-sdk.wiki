#Scope

##Scope说明
scope是OAuth2.0授权机制中authorize接口的一个参数。

通过scope，平台将开放更多的核心功能给开发者，同时也加强用户隐私保护，提升了用户体验，用户在新OAuth2.0授权页中有权利选择赋予应用的功能。

##注意事项

1:开发者需要先在应用控制台的接口管理中申请到相关的接口，才能使用scope功能，如果没有接口权限，调用时候会遇到错误。

2:满足上一条后，开发者向用户请求scope权限，就会出现高级授权页面(如下图)，当用户允许后就能正常使用接口，反之会遇到错误。

##Scope权限接口
可一次申请多个Scope权限，用逗号分隔
<table>
	<tr>
		<td>Scope参数</td>
		<td>描述</td>
	</tr>
	<tr>
		<td>base_info</td>	
		<td>请求用户的基本信息</td>
	</tr>
	<tr>
		<td>contract_info</td>
		<td>请求用户的联系信息</td>	
	</tr>
</table>

对SpringBoot的学习练习Demo笔记，拿来即用，项目中可以直接拿来用，集成MyBatis（读写分离），Redis，ActiveMQ，Scheduling（动态刷新Cron表达式），Dubbo，logback，Google身份验证器

GoogleAuthenticator

依赖于APP（Google身份验证器或阿里巴巴的身份宝），需先下载此app，
 *     调用GoogleAuthenticator.getQRBarcodeURL(,,,)进行扫码，app上会生成一个每1分钟自动刷新的
 *     当登录时，调用GoogleAuthenticator.authcode(,,)进行校验
 *
 *     注意：系统运行的时间必须 = 手机的时间（时区、时间）当校验失败时，多半是时间不一直的情况。
 *
 *     实现原理：根据特定算法SHA1PRNG，依据当前时间生成的6位密码，和银行的U盾类似.
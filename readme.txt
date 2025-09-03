保持 joyagent-jdgenie 独立运行为微服务，由 JeecgBoot 统一做用户与权限中心（RBAC + SSO），
前端通过菜单/路由把 JoyAgent 的 UI 嵌入（微前端/iframe/反向代理统一域名路径）。
joyagent-jdgenie 后端包含 Java +（可能的）Python 组件与独立构建流程，直接塞进 JeecgBoot 会增加耦合与维护成本；
明确要“加上用户管理权限设计”，这部分交给 JeecgBoot 更合适（JeecgBoot 自带完善 RBAC、菜单/数据权限、多租户扩展便利）。
并列目录 + 统一认证授权
/workspace
  ├─ jeecg-boot/            # JeecgBoot 主系统（用户、角色、菜单、权限中心）
  ├─ joyagent-jdgenie/      # 业务子系统（独立后端/前端/脚本）
  └─ gateway-or-nginx/      # 可选：统一网关层（Spring Cloud Gateway 或 Nginx）
优点
部署灵活：JoyAgent 可以独立扩缩容、与 Python 组件解耦。
清晰边界：JeecgBoot 专注账号、权限、菜单与审计；JoyAgent 专注业务。
升级低风险：任一侧升级/变更不影响对方代码库。
注意点
需要一套 SSO/JWT 单点登录；需要在 JoyAgent 实现 JWT 校验与权限映射。

1）统一登录与鉴权（SSO）
目标：JeecgBoot 发 JWT / Access Token，JoyAgent 验证并基于 Claim 做鉴权。
选型 1（快速落地）：继续用 JeecgBoot 现有 JWT（Spring Security + Token）。
在 JeecgBoot 暴露登录接口 POST /sys/login，返回 token。
把签名秘钥/公钥下发给 JoyAgent（建议改为 RSA 非对称，JoyAgent 只需公钥验签）。
JeecgBoot 在 JWT 的 claims 中塞入：userId, username, roles, permissions, tenantId, deptId 等。
选型 2（标准化）：引入 Keycloak / Spring Authorization Server 做 OAuth2/OIDC。
JeecgBoot 与 JoyAgent 都作为资源服务器；前端基于 OIDC 登录流程获取 id_token / access_token。
成本稍高，但长期演进（多系统 SSO）最省心。
先用选型 1，后续再平滑迁移到选型 2。
JoyAgent 后端增加 JWT 过滤器（示例片段）：
// 伪代码：Spring Boot Filter
@Component
public class JwtAuthFilter extends OncePerRequestFilter {

  @Autowired JwtVerifier verifier; // 使用 JeecgBoot 公钥初始化的验签器

  @Override
  protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
      throws ServletException, IOException {
    String auth = req.getHeader("Authorization"); // Bearer xxx
    if (auth != null && auth.startsWith("Bearer ")) {
      String token = auth.substring(7);
      Claims claims = verifier.verify(token); // 校验+解析
      // 将用户上下文放入 SecurityContext
      UsernamePasswordAuthenticationToken authentication =
          new UsernamePasswordAuthenticationToken(
              claims.get("username"), null,
              AuthorityUtils.createAuthorityList((String[])claims.get("permissions")));
      authentication.setDetails(new UserContext(
          (String)claims.get("userId"),
          (String)claims.get("deptId"),
          (String)claims.get("tenantId")));
      SecurityContextHolder.getContext().setAuthentication(authentication);
    }
    chain.doFilter(req, res);
  }
}

2）权限模型对齐（RBAC 映射）
JeecgBoot 常用表（典型命名，按你项目实际为准）：
sys_user、sys_role、sys_user_role
sys_permission（菜单/按钮权限）
sys_role_permission
sys_depart、sys_user_depart
-（可选）sys_tenant 及其关联
做法
JeecgBoot 仍是“唯一事实源”：用户/角色/权限都在 JeecgBoot 维护。
JoyAgent 不再单独建用户表，只需要缓存/镜像必要字段（可选）：
created_by（JeecgBoot 的 user_id）

dept_id、tenant_id（做数据权限/隔离）

JoyAgent 控制器上使用注解：

Spring Security：@PreAuthorize("hasAuthority('joyagent:task:list')")

或基于 roles：@PreAuthorize("hasRole('ADMIN')")

在 JeecgBoot 后台新增权限点（按钮权限 code）与 JoyAgent 接口/页面操作一一对应，例如：

joyagent:task:list、joyagent:task:create、joyagent:task:execute

joyagent:model:view、joyagent:model:deploy 等
角色赋权后，用户登录拿到 JWT 即具备这些 permissions，JoyAgent 按注解放行。

3）前端统一与菜单集成
在 JeecgBoot 的菜单表 sys_permission 新增 外链/路由 指向 JoyAgent 前端：
方式一（推荐）：统一域名 + 反向代理路径
例如把 JoyAgent 前端代理到 /joyagent/：
https://yourdomain.com/        -> JeecgBoot UI
https://yourdomain.com/joyagent -> JoyAgent UI（Nginx 反代到 3000）
方式二：微前端（qiankun、Module Federation）把 JoyAgent 作为子应用挂载到 JeecgBoot 菜单路由下。
方式三：iframe 外链（最省事，体验略差）。
JeecgBoot 前端路由守卫校验权限 code（与后端同名），没有权限则不显示菜单/不允许访问。
Nginx 反向代理示例：

server {
  listen 80;
  server_name yourdomain.com;

  # JeecgBoot 前端
  location / {
    proxy_pass http://jeecg-ui:80;
  }

  # JoyAgent 前端
  location /joyagent/ {
    proxy_pass http://joyagent-ui:3000;
    proxy_set_header X-Forwarded-Prefix /joyagent;
  }

  # JoyAgent 后端 API
  location /joyapi/ {
    proxy_pass http://joyagent-backend:8080/;
    proxy_set_header Authorization $http_authorization; # 透传JWT
    proxy_set_header X-User-Id $jwt_sub;                # 可选：从网关解 JWT 注入
  }
}

4）后端透传用户上下文 & 数据权限

前端每次请求 JoyAgent API 带上 Authorization: Bearer <token>。

网关或 JoyAgent 过滤器解析 JWT，把以下上下文透传到业务层：

userId、username、roles、permissions

deptId、tenantId

JoyAgent 所有写入表增加审计字段：

tenant_id、dept_id、created_by、created_time、updated_by、updated_time

常用数据权限约束（示例 MyBatis 拦截器/注解）：

仅允许读/写 tenant_id = :token.tenantId；

dept 级别：dept_id in (:myDeptChildren)；

个人级别：created_by = :token.userId。


6）审计与操作日志统一（可选但强烈建议）

在 JoyAgent 侧记录操作日志，字段包含 user_id / username / ip / ua / action / resource / result / cost_ms。

可异步写入消息队列（Kafka/RocketMQ）汇总到 JeecgBoot 的审计中心/ELK。

快速联调清单（你可以一项一项勾掉）

同级目录放置并准备 docker-compose：

jeecg-boot、joyagent-jdgenie、nginx（或 gateway）三个服务。

JeecgBoot 登录接口返回 JWT（含角色/权限/租户/部门）。

JoyAgent 接入 JWT 过滤器并完成验签/鉴权，控制器加 @PreAuthorize。

JeecgBoot 后台新增 菜单（指向 /joyagent）与 权限点（与后端注解一致）。

Nginx 统一域名反向代理，前端同域、跨应用也无需复杂 CORS。

JoyAgent 数据表新增 tenant/dept/audit 字段并落地拦截器。

E2E 测试：

不同角色登录，菜单可见性正确；

无权限访问 JoyAgent 接口被拒；

数据按租户/部门隔离生效；

日志中能看到 userId/tenantId 等审计信息。

需要就绪的最小代码/配置清单

JeecgBoot：返回 JWT 的 claims（建议）

{
  "sub": "u_12345",
  "username": "alice",
  "roles": ["admin","operator"],
  "permissions": ["joyagent:task:list","joyagent:task:create"],
  "tenantId": "t_demo",
  "deptId": "d_ai",
  "exp": 1735728000,
  "iss": "jeecg-boot"
}


JoyAgent：方法级权限示例

@RestController
@RequestMapping("/api/task")
public class TaskController {

  @PreAuthorize("hasAuthority('joyagent:task:list')")
  @GetMapping("/list")
  public Page<TaskVO> list(TaskQuery q) { ... }

  @PreAuthorize("hasAuthority('joyagent:task:create')")
  @PostMapping("/create")
  public TaskVO create(@RequestBody TaskCreateReq req, @AuthenticationPrincipal UserContext u) {
    // 自动补充 tenantId/deptId/createdBy
  }
}


表结构（示例）

ALTER TABLE joy_task
  ADD COLUMN tenant_id varchar(32) NOT NULL,
  ADD COLUMN dept_id   varchar(32) NULL,
  ADD COLUMN created_by varchar(32) NOT NULL,
  ADD COLUMN created_time timestamp NOT NULL DEFAULT now(),
  ADD COLUMN updated_by varchar(32),
  ADD COLUMN updated_time timestamp;

CREATE INDEX idx_joy_task_tenant ON joy_task(tenant_id);
CREATE INDEX idx_joy_task_dept   ON joy_task(dept_id);

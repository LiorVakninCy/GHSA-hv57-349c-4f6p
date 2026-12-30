# JavaScript all-method policy executes ungranted accessors and getter-returned functions

### Summary

ClassInstance and ClassType with allowedMethods: 'all' resolve a property before verifying that it is a class-defined method. A getter therefore executes without an attribute grant, and a prototype getter (or own static getter on ClassType) returning a plain function is accepted and invoked with guest-controlled arguments. Even a rejected own-instance scalar getter can perform a side effect before rejection.

The supplied validation records runtime reproduction on @pydantic/monty 1.7.0 and 1.8.0-beta.4. High is a proposed rating for deployments with a sensitive existing accessor/callback and the all-method policy, not a default-policy escape.

### Details

In crates/monty-js/ts/classInstance.ts, BaseWrapper.callMethod() first checks the name policy and finds the property owner. It then evaluates this.instance[name] at line 139, invoking an accessor before the all-method classification at line 140. isMethodUnderAll() checks owner identity and the returned value, rather than the property descriptor. A getter on a class prototype returning a plain function passes ClassInstance's owner !== instance check; an own static getter returning a function passes ClassType's owner === instance check. method.apply() then invokes that returned function.

Source: https://github.com/pydantic/monty/blob/96f3a8ed/crates/monty-js/ts/classInstance.ts#L131-L147
ClassInstance classification: lines 175-176; ClassType classification: lines 344-347.

An own-instance scalar getter fails the later method test but has already executed its host side effect. No lazyAttrs or eagerAttrs grant is needed for these method-call triggers. An empty/default method policy rejects the name before property lookup. Explicit lists intentionally allow named callables; those grants are not the reported bypass.

Suggested fix: inspect the owning property descriptor before reading it, and require an approved data descriptor containing the appropriate class-defined function under 'all'. Reject accessors without evaluating them. Cover prototype getters, static getters, and own-instance getters whose return values are rejected.

Version scope is limited to the two reported runtime-tested versions. The validation notes identify the same relevant implementation at commit 96f3a8ed; no earliest affected version or patched release is asserted.

### Proof of concept

Full source: poc_js.mjs in the supporting ZIP. In an isolated directory containing that file:

```sh
npm install @pydantic/monty@1.7.0
node poc_js.mjs
# Repeat in a separate directory for the prerelease:
npm install @pydantic/monty@1.8.0-beta.4
node poc_js.mjs
```

Core host setup and guest trigger:

```js
class Service {}
Object.defineProperty(Service.prototype, 'secret', {
  get() {
    events.push('prototype getter ran');
    return (x) => `GETTER CALLABLE(${x})`;
  }
});
// A session evaluates obj.secret('guest-arg') with:
// {obj: new ClassInstance(new Service(), {allowedMethods: 'all'})}
```

The attached file supplies the imports, events array, Monty pool/session lifecycle, and assertions. Reported results on both versions:

```text
A prototype getter -> GETTER CALLABLE(guest-arg)
B plain method -> class status(ok)
C own getter sideEffects = 1 | guest error = MontyRuntimeError
D static getter -> STATIC GETTER CALLABLE(static-arg)
E default wrapper denied = true
```

Expected: accessors outside the attribute policy do not execute through method syntax; getter-returned functions are not treated as class-defined methods. Actual: the getter and returned function execute, or the getter's side effect occurs before rejection. The full file asserts the successful bypass and denial cases; case E checks default-policy denial.

Evidence provenance: runtime results were supplied from a separate validation environment. The submission process reviewed the PoC and source but did not independently rerun the packages. The original all-three shell runner assumes preinstalled dependency directories; the commands above isolate this finding.

### Impact

CWE-863: Incorrect Authorization. An untrusted guest can trigger existing host getter behavior and, when the getter returns a callable, invoke that callable with chosen arguments outside the documented all-method policy. A sensitive accessor/callback could disclose host data or perform privileged host operations. The potential impact depends on what is already attached to the exposed host object.

Prerequisites: the host uses allowedMethods: 'all' and exposes an object/class containing the relevant accessor. The guest does not create or replace that host accessor. The PoC demonstrates harmless getter side effects and returned-function invocation; no arbitrary host execution or default-configuration escape is claimed. High remains deployment-dependent and subject to maintainer assessment.

Related private Python policy report: https://github.com/pydantic/monty/security/advisories/GHSA-h5h9-pr4p-xg58 . This JavaScript issue has a distinct descriptor-validation root cause. Please evaluate for a private advisory/CVE and coordinate disclosure after remediation under the repository policy.

---

## Fix status and upstream references (2026-12-31)

- **Status:** Proposed fix; open and not merged. No fixed release confirmed.
- [Monty PR #1802](https://github.com/pydantic/monty/pull/1802) — opened 2026-12-27; addresses the reported JavaScript accessor policy behavior.
- [Latest stable release v1.7.0](https://github.com/pydantic/monty/releases/tag/v1.7.0) — published 2026-11-24, before the report and proposed fix.
- Advisory remains private and in triage; no CVE. Maintainer reproduced the issue but assessed severity as Low, distinct from the reporter's High submission.

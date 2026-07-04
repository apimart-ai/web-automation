# Playwright 骨架（Python，正式可维护脚本首选）

安装：`pip install playwright && playwright install chromium`

要点：Playwright **内建 auto-wait**（定位器会自动等元素可交互），所以少写显式等待；但**业务级"成功信号"仍要自己等**（如执行日志出现"成功"）。用 `expect`/`locator.wait_for` 等条件，别 `time.sleep`。

```python
# -*- coding: utf-8 -*-
"""<站点> 批量自动化 —— 页面地图见此处：URL / 选择器 / 每步成功信号 / 风控信号"""
import time, random
from datetime import datetime
from playwright.sync_api import sync_playwright, TimeoutError as PWTimeout

BASE_URL   = "https://example.com/"
DRY_RUN    = True                     # 支付/下单类：True=不真扣款
INPUT_FILE = "input.txt"              # 每行一个账号/凭证
SUCCESS, FAILED, SKIPPED, UNKNOWN = "success.txt","failed.txt","skipped.txt","unknown.txt"

def log(m, tag="信息"): print(f"[{datetime.now():%H:%M:%S}][{tag}] {m}", flush=True)
def append(p, s):
    with open(p, "a", encoding="utf-8") as f: f.write(s + "\n")
def load(p):
    try:
        with open(p, encoding="utf-8") as f: return [x.strip() for x in f if x.strip()]
    except FileNotFoundError: return []

def login(page):
    log("[步骤1] 登录")
    page.goto(BASE_URL + "login")
    page.fill("css=form input.form-control", "USER")     # ← 按页面地图改
    page.fill("input[type=password]", "PASS")
    page.click("button:has-text('登录')")
    page.wait_for_url(lambda u: "/login" not in u, timeout=15000)   # 等离开登录页=成功

def ensure_logged_in(page):
    if "/login" in page.url:
        log("掉线，重登", "警告"); login(page)

def wait_result(page, timeout=180):
    """轮询执行日志等终态：返回 success / failed / unknown。按你页面的真实文案/类名改。"""
    deadline = time.time() + timeout
    while time.time() < deadline:
        lines = page.locator(".console-body .log-line")
        n = lines.count()
        for i in range(max(0, n - 6), n):
            t = lines.nth(i).inner_text()
            cls = lines.nth(i).get_attribute("class") or ""
            if "log-error" in cls or "失败" in t: return "failed"
            if "log-success" in cls and "成功" in t: return "success"
        page.wait_for_timeout(2000)
    return "unknown"

def already_done(page):    # 支付前查重：按"检查状态/账单"的真实文案判
    return False           # TODO

def process_one(page, cred):
    key = cred[:24]
    ensure_logged_in(page); page.goto(BASE_URL)
    # ... 按页面地图：贴凭证 / 选套餐 / 填卡（DRY_RUN 走"仅生成链接"，否则真付+确认）...
    if already_done(page): append(SKIPPED, cred); return "skipped"
    page.click("text=仅生成链接" if DRY_RUN else "text=一键协议自动支付")
    if not DRY_RUN: page.click("text=确认支付")
    r = wait_result(page)
    {"success":SUCCESS,"failed":FAILED,"unknown":UNKNOWN}[r] and append(
        {"success":SUCCESS,"failed":FAILED,"unknown":UNKNOWN}[r], cred)
    if r == "unknown": log(f"[不确定]{key} 未拿终态，人工核对，勿重跑！","警告")
    return r

def run():
    accounts = load(INPUT_FILE)
    done = set(load(SUCCESS) + load(SKIPPED))
    todo = [a for a in accounts if a not in done]
    log(f"待处理 {len(todo)}/{len(accounts)}  DRY_RUN={DRY_RUN}")
    ok=fail=skip=unk=0
    with sync_playwright() as p:
        ctx = p.chromium.launch(headless=False).new_context(
            user_agent="Mozilla/5.0 ... Chrome/131.0.0.0 Safari/537.36",
            viewport={"width": random.choice([1920,1440,1536]), "height": 900},
            # proxy={"server": "socks5://user:pass@host:port"},
        )
        page = ctx.new_page()
        try:
            login(page)
            for i, cred in enumerate(todo, 1):
                log(f"===== [{i}/{len(todo)}] =====")
                try:
                    r = process_one(page, cred)
                    ok+=r=="success"; fail+=r=="failed"; skip+=r=="skipped"; unk+=r=="unknown"
                except Exception as e:
                    fail+=1; append(FAILED, f"{cred}\t{type(e).__name__}: {e}")
                    log(f"[异常]{cred[:24]}: {e}", "失败")
                page.wait_for_timeout(random.randint(2000,5000))   # 限速
        finally:
            ctx.close()
    log(f"完成：成功{ok}/失败{fail}/跳过{skip}/不确定{unk}", "成功")

if __name__ == "__main__":
    run()
```

<h1 align="center">Hi, I'm Herdiyanitdev</h1>
<h3 align="center">AppSec & DevSecOps Engineer | Security Researcher | IT Professional</h3>

- My projects are available at [GitHub](https://github.com/herdiyana256)
- Areas of expertise: Web Security, iOS & Android Engineer, DevSecOps, CI/CD Pipeline Security, Scripting & Automation
- Contact: [herdiyan@kreasipdf.com](mailto:herdiyan@kreasipdf.com)
- Founder of [KreasiPDF](https://kreasipdf.com)

<p align="center">
  <a href="https://www.kreasipdf.com" target="_blank">
    <img src="https://www.kreasipdf.com/logo_light.png" alt="KreasiPDF Logo" height="50" />
  </a>
</p>

---

<p align="center">
  <a href="https://hackerone.com/herdiyanitdev?type=user" target="_blank">
    <img src="https://img.shields.io/badge/HackerOne-herdiyanitdev-red?style=for-the-badge&logo=hackerone&logoColor=white" alt="HackerOne Profile" />
  </a>
  &nbsp;
  <a href="https://bugcrowd.com/h/SpecterByteXa6d1b44b-77cd-44f5-a153-953d8c47c125" target="_blank">
    <img src="https://img.shields.io/badge/Bugcrowd-SpecterByteX-orange?style=for-the-badge&logo=bugcrowd&logoColor=white" alt="Bugcrowd Profile" />
  </a>
  &nbsp;
  <a href="https://yeswehack.com/hunters/herdiyanitdev" target="_blank">
    <img src="https://img.shields.io/badge/YesWeHack-herdiyanitdev-brightgreen?style=for-the-badge&logoColor=white" alt="YesWeHack Profile" />
  </a>
</p>

---

<h2 align="center">🏅 Hall of Fame & Security Achievements</h2>

<table align="center">
  <tr>
    <th>Organization</th>
    <th>Finding</th>
    <th>Platform</th>
    <th>Year</th>
  </tr>
    <tr>
    <td>🔷 <b>Google OSS VRP</b> (dart-lang/sdk)</td>
    <td>Applied the DevTools server Origin check to all <code>api/*</code> methods in <code>package:dds</code> (previously scoped to <code>/api/sse</code> only). A cross-origin request from any website could reach handlers that run <code>flutter analyze --android</code> / <code>xcodebuild</code> against an attacker-chosen path, since the Host check alone cannot tell a hostile page from DevTools itself. Now returns 403 before any handler runs. (<a href="https://github.com/dart-lang/sdk/pull/64077" target="_blank">PR #64077</a> · <a href="https://dart.googlesource.com/sdk/+/a8df0e37095d4b432d805b6ea4910224dd4ac145" target="_blank">commit a8df0e3</a>, landed via CL 538360)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scalibr)</td>
    <td>Added new <code>python/condaenv</code> extractor for Conda declarative environments (<code>environment.yml</code> / <code>environment.yaml</code>), closing a previously unsupported software inventory gap. Increased default inventory coverage by 90.5% across 12 real-world repositories, identifying 636 previously missed unique PURLs. OSV API matching across 194 manifests returned 2,620 advisory records and 1,229 distinct CVEs, subject to Conda-to-PyPI mapping limitations. (<a href="https://github.com/google/osv-scalibr/pull/2552" target="_blank">PR #2552</a>, merged via Copybara)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scalibr)</td>
    <td>Added new <code>r/rpkg</code> extractor for CRAN and Bioconductor packages. R-based container scans (rocker/r-ver, rocker/tidyverse, bioconductor) returned zero package inventory because installed packages' <code>DESCRIPTION</code> (DCF) files were never read, so none of the OSV.dev CRAN (RSEC) advisories could match and scans returned a false clean result. The only prior R extractor, <code>r/renvlock</code>, covered only projects using renv. (<a href="https://github.com/google/osv-scalibr/pull/2040" target="_blank">PR #2040</a>)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scalibr)</td>
    <td>Fixed <code>os/apk</code> extractor to map the MinimOS ecosystem - MinimOS container packages were routed to Alpine, so all 142,464 MINI-* advisories on OSV.dev (9,337 distinct CVEs, 8,987 packages) were unreachable and scans returned a false clean result. (<a href="https://github.com/google/osv-scalibr/pull/2406" target="_blank">PR #2406</a>)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🎯 <b>YesWeHack Dojo #54</b></td>
    <td>Auth Bypass in Highscore via Duplicate JSON Key Injection - UTF-8 byte vs UTF-16 <code>length</code> mismatch in the session filter smuggles a second <code>"session"</code> key past byte-by-byte validation, overriding the ORM WHERE clause (CWE-287)</td>
    <td>YesWeHack Dojo</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔐 <b>Keycloak</b></td>
    <td>Improper Access Control on <code>/admin/realms/&lt;realm&gt;/clients/&lt;client&gt;/service-account-user</code> bypasses Declarative User Profile view permissions, disclosing service-account PII (email, firstName) to a caller holding only view-clients (CWE-862, CWE-200)</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔐 <b>Keycloak</b></td>
    <td>IDOR on Identity Brokering API V1 <code>/realms/&lt;realm&gt;/broker/&lt;idp&gt;/token</code> - a realm-wide read-token role instead of a per-provider check lets any client read the stored OAuth tokens of every linked identity provider (CWE-639, CWE-863)</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔐 <b>Keycloak</b></td>
    <td>Improper Access Control in the SCIM API on <code>/realms/&lt;realm&gt;/scim/v2/Users/&lt;id&gt;</code> POST/PUT/PATCH bypass Declarative User Profile edit permissions, letting a manage-users client rewrite protected attributes, even ones locked edit:[] (CWE-863, CWE-284)</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>📦 <b>Easyship</b></td>
    <td>Exposed Addressy (Loqate) API key in client-side JS bundle with no domain restriction, enabling unauthorized quota-draining API abuse (CWE-798)</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>📌 <b>Pinterest</b> (secor)</td>
    <td>Path Traversal via Kafka message field in secor's <code>SplitByFieldMessageParser</code> - the attacker-controlled <code>event_type</code> field is used unsanitised as the first path component, so a Kafka producer can inject <code>../</code> to make secor write and overwrite files outside the configured storage prefix (cross-dataset overwrite in the same S3 bucket / arbitrary filesystem write, CWE-22). (<a href="https://github.com/pinterest/secor/blob/master/src/main/java/com/pinterest/secor/parser/SplitByFieldMessageParser.java#L54" target="_blank">secor source</a>)</td>
    <td>Bugcrowd</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scalibr)</td>
    <td>Fixed <code>os/rpm</code> extractor to map AlmaLinux ecosystem - previously zero ALSA advisories detected across 1B+ pulled AlmaLinux container images. (<a href="https://github.com/google/osv-scalibr/pull/2148" target="_blank">PR #2148</a>)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scalibr)</td>
    <td>Fixed <code>os/rpm</code> extractor to map Mageia ecosystem - previously zero MGASA advisories detected across 5,900+ tracked Mageia OSV.dev entries. (<a href="https://github.com/google/osv-scalibr/pull/2199" target="_blank">PR #2199</a>)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scalibr)</td>
    <td>Fixed <code>os/rpm</code> extractor to map the openSUSE Leap ecosystem - container scans previously returned zero advisories because the openSUSE OSID went unhandled. (<a href="https://github.com/google/osv-scalibr/pull/2290" target="_blank">PR #2290</a>)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scanner)</td>
    <td>Added end-to-end test coverage for openSUSE Leap ecosystem mapping in osv-scanner, locking in the fix downstream. (<a href="https://github.com/google/osv-scanner/pull/2937" target="_blank">PR #2937</a>)</td>
    <td>Google OSS VRP (PRP)</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🌐 <b>Angular CLI</b> (build-angular)</td>
    <td>OS command injection hardening in SSR dev server builder - <code>outputPath</code> from <code>angular.json</code> was interpolated into a shell string with <code>shell: true</code>, allowing <code>$()</code> command substitution. Fixed via 3-arg <code>spawn()</code> (<a href="https://github.com/angular/angular-cli/pull/33479" target="_blank">PR #33479</a>). Classified by maintainers as hardening, not a vulnerability.</td>
    <td>Google OSS VRP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🤖 <b>Google ADK</b> (adk-python)</td>
    <td>Redacted the database password from <code>DatabaseSessionService</code> engine-creation errors and session-migration logs - a networked connection URI leaked its password verbatim into exceptions and logs (CWE-532). Fix extended by maintainers to query-parameter secrets and four further migration log sites. (<a href="https://github.com/google/adk-python/pull/6485" target="_blank">PR #6485</a>, merged via Copybara)</td>
    <td>Google OSS VRP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>☁️ <b>Google OSS VRP</b> (go-cloud)</td>
    <td>A batch of merged security-hardening fixes across go-cloud cloud drivers: Vault API path traversal in <code>secrets/hashivault</code> and <code>runtimevar/hashivault</code> (CWE-22/863, <a href="https://github.com/google/go-cloud/pull/3763" target="_blank">#3763</a>/<a href="https://github.com/google/go-cloud/pull/3764" target="_blank">#3764</a>), SNS-envelope forgery in <code>pubsub/awssnssqs</code> (CWE-345, <a href="https://github.com/google/go-cloud/pull/3762" target="_blank">#3762</a>), credential-in-error leaks in the Postgres/MySQL drivers (CWE-532, <a href="https://github.com/google/go-cloud/pull/3752" target="_blank">#3752</a>/<a href="https://github.com/google/go-cloud/pull/3753" target="_blank">#3753</a>), a cleartext-password auth downgrade (<a href="https://github.com/google/go-cloud/pull/3761" target="_blank">#3761</a>), and unrecovered-panic DoS in <code>docstore/awsdynamodb</code> (<a href="https://github.com/google/go-cloud/pull/3754" target="_blank">#3754</a>/<a href="https://github.com/google/go-cloud/pull/3760" target="_blank">#3760</a>).</td>
    <td>Google OSS VRP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>☁️ <b>Nextcloud</b></td>
    <td>OCS Share API exposes full Argon2id password hash of password-protected link shares via <code>/ocs/v2.php/apps/files_sharing/api/v1/shares</code>, enabling offline brute-force attacks without rate limiting.</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔐 <b>Keycloak</b></td>
    <td>Cross-client token introspection IDOR via <code>/realms/{realm}/protocol/openid-connect/token/introspect</code> - any confidential OAuth client can introspect tokens issued to other clients, leaking full PII and session metadata (username, email, sub, roles, session state) without authorization. Fixed in Keycloak 26.6.3. (<a href="https://www.cve.org/CVERecord?id=CVE-2026-37979" target="_blank">CVE-2026-37979</a>)</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🐹 <b>Go</b> (golang/x/image)</td>
    <td>VP8L decoder validation-ordering flaw - dimension check ran <i>after</i> a 1 GiB allocation instead of before. Credited by the Go team in <a href="https://github.com/golang/go/issues/80063" target="_blank">golang/go#80063</a>; fix landed in CL 792240. Classified as a hardening measure.</td>
    <td>Google OSS VRP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scanner)</td>
    <td>Enabled Swift PackageResolved plugin to detect SwiftURL ecosystem CVEs - fixing zero CVE matches for SPM packages previously misidentified as CocoaPods (<a href="https://github.com/google/osv-scanner/pull/2801" target="_blank">PR #2801</a>)</td>
    <td>Google OSS VRP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔬 <b>Google OSS VRP</b> (osv-scalibr)</td>
    <td>Ecosystem misclassification fix causing zero CVE matches for Wolfi OS and Chainguard container images</td>
    <td>Google OSS VRP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🚀 <b>NASA</b> (globe.gov)</td>
    <td>Information Disclosure on official government platform</td>
    <td>Bugcrowd VDP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🌐 <b>Google OSS VRP</b> (Angular)</td>
    <td>Critical vulnerability in CI/CD pipeline affecting widely used open source project</td>
    <td>Google OSS VRP</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔑 <b>OpenProject</b></td>
    <td>Improper Access Control leading to unauthorized cross-project data manipulation (<a href="https://www.cve.org/CVERecord?id=CVE-2026-27722" target="_blank">CVE-2026-27722</a> · <a href="https://github.com/opf/openproject/security/advisories/GHSA-xw8w-4qxm-g9gv" target="_blank">GHSA-xw8w-4qxm-g9gv</a>)</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>📋 <b>OpenProject</b></td>
    <td>Authentication logic flaw enabling account compromise</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>📊 <b>OpenProject</b></td>
    <td>Improper Access Control on sensitive reporting module</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>💳 <b>PayPal</b></td>
    <td>Business Logic vulnerability in payment processing workflow</td>
    <td>HackerOne</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🏨 <b>Shiji Group</b></td>
    <td>Broken Access Control on enterprise hospitality management platform</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>📰 <b>Geenius Meedia</b></td>
    <td>Multiple Business Logic vulnerabilities across subscription and content delivery systems</td>
    <td>YesWeHack</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🔧 <b>cURL</b></td>
    <td>Functional regression in core authentication implementation</td>
    <td>HackerOne</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🎯 <b>YesWeHack Dojo #49</b></td>
    <td>Challenge Winner - exploitation chain achieving restricted file access</td>
    <td>YesWeHack Dojo</td>
    <td>2026</td>
  </tr>
  <tr>
    <td>🎯 <b>YesWeHack Dojo #50</b></td>
    <td>Challenge Winner - bypass of security controls with bonus points awarded</td>
    <td>YesWeHack Dojo</td>
    <td>2026</td>
  </tr>
</table>

---

<h3 align="left">Connect with me:</h3>
<p align="left">
  <a href="https://www.linkedin.com/in/herdiyan-adam-putra" target="_blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn" height="30" width="40" /></a>
  <a href="https://www.instagram.com/herdiyanitdev/" target="_blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/instagram.svg" alt="Instagram" height="30" width="40" /></a>
</p>

---

<h3 align="left">🛡️ Security Tools:</h3>
<p align="left">
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white" alt="Burp Suite"/>
  <img src="https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white" alt="Metasploit"/>
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge&logo=nmap&logoColor=white" alt="Nmap"/>
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark"/>
  <img src="https://img.shields.io/badge/OWASP%20ZAP-00549E?style=for-the-badge&logo=owasp&logoColor=white" alt="OWASP ZAP"/>
  <img src="https://img.shields.io/badge/Nuclei-00ADD8?style=for-the-badge&logoColor=white" alt="Nuclei"/>
  <img src="https://img.shields.io/badge/ffuf-black?style=for-the-badge&logoColor=white" alt="ffuf"/>
</p>

<h3 align="left">⚙️ DevOps & Infrastructure:</h3>
<p align="left">
  <a href="https://www.docker.com/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="40" height="40"/></a>
  <a href="https://kubernetes.io" target="_blank"><img src="https://www.vectorlogo.zone/logos/kubernetes/kubernetes-icon.svg" alt="Kubernetes" width="40" height="40"/></a>
  <a href="https://grafana.com" target="_blank"><img src="https://www.vectorlogo.zone/logos/grafana/grafana-icon.svg" alt="Grafana" width="40" height="40"/></a>
  <a href="https://prometheus.io/" target="_blank"><img src="https://www.vectorlogo.zone/logos/prometheusio/prometheusio-icon.svg" alt="Prometheus" width="40" height="40"/></a>
  <a href="https://nginx.org/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nginx/nginx-original.svg" alt="Nginx" width="40" height="40"/></a>
  <a href="https://git-scm.com/" target="_blank"><img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="40" height="40"/></a>
  <a href="https://www.linux.org/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" width="40" height="40"/></a>
  <a href="https://aws.amazon.com" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" alt="AWS" width="40" height="40"/></a>
</p>

<h3 align="left">💻 Languages & Web Tools:</h3>
<p align="left">
  <a href="https://reactjs.org/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="React" width="40" height="40"/></a>
  <a href="https://vuejs.org/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vuejs/vuejs-original-wordmark.svg" alt="Vue.js" width="40" height="40"/></a>
  <a href="https://angular.io" target="_blank"><img src="https://angular.io/assets/images/logos/angular/angular.svg" alt="Angular" width="40" height="40"/></a>
  <a href="https://nextjs.org/" target="_blank"><img src="https://cdn.worldvectorlogo.com/logos/nextjs-2.svg" alt="Next.js" width="40" height="40"/></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40"/></a>
  <a href="https://www.typescriptlang.org/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="TypeScript" width="40" height="40"/></a>
  <a href="https://go.dev/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/go/go-original.svg" alt="Go" width="40" height="40"/></a>
  <a href="https://www.php.net" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg" alt="PHP" width="40" height="40"/></a>
  <a href="https://tailwindcss.com/" target="_blank"><img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" alt="Tailwind" width="40" height="40"/></a>
  <a href="https://sass-lang.com" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sass/sass-original.svg" alt="Sass" width="40" height="40"/></a>
  <a href="https://nodejs.org" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="Node.js" width="40" height="40"/></a>
  <a href="https://expressjs.com" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original-wordmark.svg" alt="Express" width="40" height="40"/></a>
  <a href="https://laravel.com/" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" alt="Laravel" width="40" height="40"/></a>
  <a href="https://www.mongodb.com/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="MongoDB" width="40" height="40"/></a>
  <a href="https://www.mysql.com/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="MySQL" width="40" height="40"/></a>
  <a href="https://www.postgresql.org" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="PostgreSQL" width="40" height="40"/></a>
</p>

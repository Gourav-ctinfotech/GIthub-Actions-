<div style="background-color:black; color:white; padding:30px; font-family:'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; line-height:1.6;">

<h1 style="color:#00ffcc;">🚀 Production-Grade GitHub Actions CI/CD Setup for Node.js on EC2</h1>

<h2 style="color:#ffcc00;">1. Prerequisites</h2>
<p>Ensure your EC2 instance (Ubuntu) has the following:</p>
<ul>
<li>Node.js installed</li>
<li>PM2 installed for process management</li>
<li>Git installed and configured</li>
<li>A GitHub repository for your backend code</li>
<li>Local machine or terminal access to the EC2 instance</li>
</ul>

<hr style="border-color:#555;">

<h2 style="color:#ffcc00;">2. Generate SSH Keys for CI/CD</h2>

<h3 style="color:#00ffcc;">2.1 EC2 Deploy Key (EC2 → GitHub)</h3>
<p>This key allows <strong>EC2 to pull code from GitHub</strong>.</p>
<pre style="background-color:#222; color:#ffffff; padding:15px; border-radius:5px; overflow-x:auto;">
ssh-keygen -t ed25519 -C "ec2-deploy-key" -f ~/.ssh/github-deploy-key
</pre>
<p>Add the <strong>public key</strong> (<code>~/.ssh/github-deploy-key.pub</code>) to your GitHub repository as a <strong>read-only deploy key</strong>.</p>
<pre style="background-color:#222; color:#ffffff; padding:15px; border-radius:5px; overflow-x:auto;">
cd ~/golf_backend/backend
git init
git remote add origin git@github.com:YOUR_USERNAME/YOUR_REPO.git
git fetch origin
git checkout -b main
git pull origin main
</pre>

<hr style="border-color:#555;">

<h3 style="color:#00ffcc;">2.2 GitHub Actions SSH Key (Actions → EC2)</h3>
<p>This key allows <strong>GitHub Actions to SSH into EC2</strong> for deployment.</p>
<pre style="background-color:#222; color:#ffffff; padding:15px; border-radius:5px; overflow-x:auto;">
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github-actions-key
</pre>
<p>Add the <strong>private key</strong> to GitHub <strong>Secrets</strong> as <code>EC2_SSH_KEY</code>.</p>
<p>Add the <strong>public key</strong> to EC2 <code>~/.ssh/authorized_keys</code> for the deploy user (usually <code>ubuntu</code>).</p>
<blockquote style="border-left: 4px solid #ff6666; padding-left: 10px; color:#ff9999;">
⚠️ Tip: Make sure the permissions on <code>~/.ssh/authorized_keys</code> are correct:
<pre style="background-color:#222; color:#ffffff; padding:10px; border-radius:5px; overflow-x:auto;">
chmod 600 ~/.ssh/authorized_keys
</pre>
</blockquote>

</div>


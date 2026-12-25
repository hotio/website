---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag27125" onclick="CopyToClipboard('tag27125');return false;" class="tag-decoration">nightly</div><div id="tag13133" onclick="CopyToClipboard('tag13133');return false;" class="tag-decoration">nightly-30897e5</div><div id="tag3421" onclick="CopyToClipboard('tag3421');return false;" class="tag-decoration">nightly-ae992d5e5c23b0d195921ead4931c7c3b740d11a</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/30897e53d0ec4b959e38e470c30151f1d0f328e9" target="_blank">Modified: packages.txt</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51863101138" target="_blank">2026-12-25 23:17:45</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22716" onclick="CopyToClipboard('tag22716');return false;" class="tag-decoration">release</div><div id="tag7693" onclick="CopyToClipboard('tag7693');return false;" class="tag-decoration">release-071ba06</div><div id="tag24330" onclick="CopyToClipboard('tag24330');return false;" class="tag-decoration">release-5.2.0</div><div id="tag4715" onclick="CopyToClipboard('tag4715');return false;" class="tag-decoration">release-v5</div><div id="tag16926" onclick="CopyToClipboard('tag16926');return false;" class="tag-decoration">release-v5.2</div><div id="tag1593" onclick="CopyToClipboard('tag1593');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/071ba06e5a61a20052043c95042caa85ef3d637e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51409442206" target="_blank">2026-12-23 18:40:35</a></td></tr>
<tr><td><div id="tag23430" onclick="CopyToClipboard('tag23430');return false;" class="tag-decoration">testing</div><div id="tag21143" onclick="CopyToClipboard('tag21143');return false;" class="tag-decoration">testing-588b74c</div><div id="tag30960" onclick="CopyToClipboard('tag30960');return false;" class="tag-decoration">testing-5.2.1RC1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/588b74c753fa60a0fabdd26d7da893bd9be8974d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51409417120" target="_blank">2026-12-23 18:40:30</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"

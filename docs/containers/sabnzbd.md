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
<tr><td><div id="tag26748" onclick="CopyToClipboard('tag26748');return false;" class="tag-decoration">nightly</div><div id="tag27434" onclick="CopyToClipboard('tag27434');return false;" class="tag-decoration">nightly-0178bd5</div><div id="tag17435" onclick="CopyToClipboard('tag17435');return false;" class="tag-decoration">nightly-b3f815a3441a1f5cb33a0bc3c1ec1adb269c610d</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/0178bd50649e7c89b5fe4771c418b1e1cb2ce62f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51409404822" target="_blank">2026-12-23 18:40:25</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag9485" onclick="CopyToClipboard('tag9485');return false;" class="tag-decoration">release</div><div id="tag4418" onclick="CopyToClipboard('tag4418');return false;" class="tag-decoration">release-071ba06</div><div id="tag6285" onclick="CopyToClipboard('tag6285');return false;" class="tag-decoration">release-5.2.0</div><div id="tag30937" onclick="CopyToClipboard('tag30937');return false;" class="tag-decoration">release-v5</div><div id="tag16186" onclick="CopyToClipboard('tag16186');return false;" class="tag-decoration">release-v5.2</div><div id="tag16392" onclick="CopyToClipboard('tag16392');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/071ba06e5a61a20052043c95042caa85ef3d637e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51409442206" target="_blank">2026-12-23 18:40:35</a></td></tr>
<tr><td><div id="tag16754" onclick="CopyToClipboard('tag16754');return false;" class="tag-decoration">testing</div><div id="tag22841" onclick="CopyToClipboard('tag22841');return false;" class="tag-decoration">testing-588b74c</div><div id="tag28665" onclick="CopyToClipboard('tag28665');return false;" class="tag-decoration">testing-5.2.1RC1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/588b74c753fa60a0fabdd26d7da893bd9be8974d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51409417120" target="_blank">2026-12-23 18:40:30</a></td></tr>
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

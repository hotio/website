---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6938" onclick="CopyToClipboard('tag6938');return false;" class="tag-decoration">release</div><div id="tag12646" onclick="CopyToClipboard('tag12646');return false;" class="tag-decoration">release-86189e3</div><div id="tag27079" onclick="CopyToClipboard('tag27079');return false;" class="tag-decoration">release-0.25.176</div><div id="tag7502" onclick="CopyToClipboard('tag7502');return false;" class="tag-decoration">release-v0</div><div id="tag18897" onclick="CopyToClipboard('tag18897');return false;" class="tag-decoration">release-v0.25</div><div id="tag30611" onclick="CopyToClipboard('tag30611');return false;" class="tag-decoration">release-v0.25.176</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/86189e355c6b55a409ff26d07f364ea97a70533b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49538500947" target="_blank">2026-12-15 12:19:59</a></td></tr>
<tr><td><div id="tag11719" onclick="CopyToClipboard('tag11719');return false;" class="tag-decoration">testing</div><div id="tag16892" onclick="CopyToClipboard('tag16892');return false;" class="tag-decoration">testing-184f49c</div><div id="tag30698" onclick="CopyToClipboard('tag30698');return false;" class="tag-decoration">testing-0.25.176</div><div id="tag30874" onclick="CopyToClipboard('tag30874');return false;" class="tag-decoration">testing-v0</div><div id="tag9714" onclick="CopyToClipboard('tag9714');return false;" class="tag-decoration">testing-v0.25</div><div id="tag32172" onclick="CopyToClipboard('tag32172');return false;" class="tag-decoration">testing-v0.25.176</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/184f49cd3150a05b651d08493017e994ca28a308" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49538509238" target="_blank">2026-12-15 12:20:02</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"

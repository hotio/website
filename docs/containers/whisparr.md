---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6927" onclick="CopyToClipboard('tag6927');return false;" class="tag-decoration">v2</div><div id="tag20668" onclick="CopyToClipboard('tag20668');return false;" class="tag-decoration">v2-63dfe5b</div><div id="tag13920" onclick="CopyToClipboard('tag13920');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag22537" onclick="CopyToClipboard('tag22537');return false;" class="tag-decoration">v2-v2</div><div id="tag24760" onclick="CopyToClipboard('tag24760');return false;" class="tag-decoration">v2-v2.3</div><div id="tag697" onclick="CopyToClipboard('tag697');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/63dfe5b72f4b02baa594a19aee784a3083405fac" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814775551" target="_blank">2026-12-02 05:07:22</a></td></tr>
<tr><td><div id="tag15975" onclick="CopyToClipboard('tag15975');return false;" class="tag-decoration">v2-develop</div><div id="tag14058" onclick="CopyToClipboard('tag14058');return false;" class="tag-decoration">v2-develop-f1bbcc8</div><div id="tag16865" onclick="CopyToClipboard('tag16865');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag30209" onclick="CopyToClipboard('tag30209');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag26300" onclick="CopyToClipboard('tag26300');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag26359" onclick="CopyToClipboard('tag26359');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f1bbcc850f85b943dacdd0fa039bd5dc7e334b1c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/46814774858" target="_blank">2026-12-02 05:07:21</a></td></tr>
<tr><td><div id="tag14573" onclick="CopyToClipboard('tag14573');return false;" class="tag-decoration">v3</div><div id="tag5035" onclick="CopyToClipboard('tag5035');return false;" class="tag-decoration">v3-3c6cfd8</div><div id="tag25046" onclick="CopyToClipboard('tag25046');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag19797" onclick="CopyToClipboard('tag19797');return false;" class="tag-decoration">v3-v3</div><div id="tag17560" onclick="CopyToClipboard('tag17560');return false;" class="tag-decoration">v3-v3.6</div><div id="tag11835" onclick="CopyToClipboard('tag11835');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/3c6cfd82238c1b9315fbd2fcb6223892c482d2c8" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045245685" target="_blank">2026-12-03 05:48:10</a></td></tr>
<tr><td><div id="tag21380" onclick="CopyToClipboard('tag21380');return false;" class="tag-decoration">v3-develop</div><div id="tag30717" onclick="CopyToClipboard('tag30717');return false;" class="tag-decoration">v3-develop-f0db9e3</div><div id="tag2314" onclick="CopyToClipboard('tag2314');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag30718" onclick="CopyToClipboard('tag30718');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag27043" onclick="CopyToClipboard('tag27043');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag8539" onclick="CopyToClipboard('tag8539');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/f0db9e3fc23dd87113acad9890b0c4b3210aee03" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/47045250469" target="_blank">2026-12-03 05:48:13</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"

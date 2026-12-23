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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18834" onclick="CopyToClipboard('tag18834');return false;" class="tag-decoration">v2</div><div id="tag15284" onclick="CopyToClipboard('tag15284');return false;" class="tag-decoration">v2-271bd57</div><div id="tag13733" onclick="CopyToClipboard('tag13733');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag23356" onclick="CopyToClipboard('tag23356');return false;" class="tag-decoration">v2-v2</div><div id="tag10035" onclick="CopyToClipboard('tag10035');return false;" class="tag-decoration">v2-v2.3</div><div id="tag2894" onclick="CopyToClipboard('tag2894');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/271bd5700543b6c01df18acbb544e482bdac88a2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974224776" target="_blank">2026-12-22 04:41:29</a></td></tr>
<tr><td><div id="tag10053" onclick="CopyToClipboard('tag10053');return false;" class="tag-decoration">v2-develop</div><div id="tag4851" onclick="CopyToClipboard('tag4851');return false;" class="tag-decoration">v2-develop-fb31e24</div><div id="tag4253" onclick="CopyToClipboard('tag4253');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag27928" onclick="CopyToClipboard('tag27928');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag23914" onclick="CopyToClipboard('tag23914');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag21829" onclick="CopyToClipboard('tag21829');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/fb31e24d76cb9c82348d971e89fb9c0ed94e75e4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/51356343102" target="_blank">2026-12-23 14:29:09</a></td></tr>
<tr><td><div id="tag27909" onclick="CopyToClipboard('tag27909');return false;" class="tag-decoration">v3</div><div id="tag22161" onclick="CopyToClipboard('tag22161');return false;" class="tag-decoration">v3-d516d49</div><div id="tag13607" onclick="CopyToClipboard('tag13607');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag19051" onclick="CopyToClipboard('tag19051');return false;" class="tag-decoration">v3-v3</div><div id="tag19526" onclick="CopyToClipboard('tag19526');return false;" class="tag-decoration">v3-v3.6</div><div id="tag4242" onclick="CopyToClipboard('tag4242');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/d516d49cc2f36e29688f2c5059112987c563f9f4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974267093" target="_blank">2026-12-22 04:41:47</a></td></tr>
<tr><td><div id="tag17510" onclick="CopyToClipboard('tag17510');return false;" class="tag-decoration">v3-develop</div><div id="tag15692" onclick="CopyToClipboard('tag15692');return false;" class="tag-decoration">v3-develop-5695205</div><div id="tag23875" onclick="CopyToClipboard('tag23875');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag10072" onclick="CopyToClipboard('tag10072');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag11641" onclick="CopyToClipboard('tag11641');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag4532" onclick="CopyToClipboard('tag4532');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/5695205b19f3728527ca3bca1571e43929360188" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/50974238959" target="_blank">2026-12-22 04:41:35</a></td></tr>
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

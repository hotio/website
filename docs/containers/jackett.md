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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1081" onclick="CopyToClipboard('tag1081');return false;" class="tag-decoration">release</div><div id="tag3514" onclick="CopyToClipboard('tag3514');return false;" class="tag-decoration">release-a0762e7</div><div id="tag432" onclick="CopyToClipboard('tag432');return false;" class="tag-decoration">release-0.25.126</div><div id="tag3836" onclick="CopyToClipboard('tag3836');return false;" class="tag-decoration">release-v0</div><div id="tag1971" onclick="CopyToClipboard('tag1971');return false;" class="tag-decoration">release-v0.25</div><div id="tag18679" onclick="CopyToClipboard('tag18679');return false;" class="tag-decoration">release-v0.25.126</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/a0762e75c48279dcda4cd4376825e348edaffd1a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48640144466" target="_blank">2026-12-10 20:27:21</a></td></tr>
<tr><td><div id="tag9486" onclick="CopyToClipboard('tag9486');return false;" class="tag-decoration">testing</div><div id="tag1784" onclick="CopyToClipboard('tag1784');return false;" class="tag-decoration">testing-393f4ca</div><div id="tag490" onclick="CopyToClipboard('tag490');return false;" class="tag-decoration">testing-0.25.126</div><div id="tag23536" onclick="CopyToClipboard('tag23536');return false;" class="tag-decoration">testing-v0</div><div id="tag972" onclick="CopyToClipboard('tag972');return false;" class="tag-decoration">testing-v0.25</div><div id="tag16003" onclick="CopyToClipboard('tag16003');return false;" class="tag-decoration">testing-v0.25.126</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/393f4ca88f6e38eea0410628fcfef3fc3db5534b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/48640152425" target="_blank">2026-12-10 20:27:23</a></td></tr>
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

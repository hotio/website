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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1720" onclick="CopyToClipboard('tag1720');return false;" class="tag-decoration">release</div><div id="tag31104" onclick="CopyToClipboard('tag31104');return false;" class="tag-decoration">release-9271b93</div><div id="tag30676" onclick="CopyToClipboard('tag30676');return false;" class="tag-decoration">release-0.25.103</div><div id="tag15461" onclick="CopyToClipboard('tag15461');return false;" class="tag-decoration">release-v0</div><div id="tag10360" onclick="CopyToClipboard('tag10360');return false;" class="tag-decoration">release-v0.25</div><div id="tag15094" onclick="CopyToClipboard('tag15094');return false;" class="tag-decoration">release-v0.25.103</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/9271b93d9b9194e7c81e0cb79eba1274890c971a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47659807694" target="_blank">2026-12-06 14:15:51</a></td></tr>
<tr><td><div id="tag28175" onclick="CopyToClipboard('tag28175');return false;" class="tag-decoration">testing</div><div id="tag27945" onclick="CopyToClipboard('tag27945');return false;" class="tag-decoration">testing-ac9b8e6</div><div id="tag10693" onclick="CopyToClipboard('tag10693');return false;" class="tag-decoration">testing-0.25.103</div><div id="tag6490" onclick="CopyToClipboard('tag6490');return false;" class="tag-decoration">testing-v0</div><div id="tag15430" onclick="CopyToClipboard('tag15430');return false;" class="tag-decoration">testing-v0.25</div><div id="tag3664" onclick="CopyToClipboard('tag3664');return false;" class="tag-decoration">testing-v0.25.103</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/ac9b8e623053d657620a9a67e75fff97a6f03b54" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47659810523" target="_blank">2026-12-06 14:15:53</a></td></tr>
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

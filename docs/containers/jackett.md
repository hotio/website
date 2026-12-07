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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag19101" onclick="CopyToClipboard('tag19101');return false;" class="tag-decoration">release</div><div id="tag22196" onclick="CopyToClipboard('tag22196');return false;" class="tag-decoration">release-9271b93</div><div id="tag30262" onclick="CopyToClipboard('tag30262');return false;" class="tag-decoration">release-0.25.103</div><div id="tag31945" onclick="CopyToClipboard('tag31945');return false;" class="tag-decoration">release-v0</div><div id="tag8689" onclick="CopyToClipboard('tag8689');return false;" class="tag-decoration">release-v0.25</div><div id="tag22791" onclick="CopyToClipboard('tag22791');return false;" class="tag-decoration">release-v0.25.103</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/9271b93d9b9194e7c81e0cb79eba1274890c971a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47659807694" target="_blank">2026-12-06 14:15:51</a></td></tr>
<tr><td><div id="tag13650" onclick="CopyToClipboard('tag13650');return false;" class="tag-decoration">testing</div><div id="tag9125" onclick="CopyToClipboard('tag9125');return false;" class="tag-decoration">testing-61b7232</div><div id="tag28451" onclick="CopyToClipboard('tag28451');return false;" class="tag-decoration">testing-0.25.109</div><div id="tag9029" onclick="CopyToClipboard('tag9029');return false;" class="tag-decoration">testing-v0</div><div id="tag13020" onclick="CopyToClipboard('tag13020');return false;" class="tag-decoration">testing-v0.25</div><div id="tag24456" onclick="CopyToClipboard('tag24456');return false;" class="tag-decoration">testing-v0.25.109</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/61b7232ce813ef0110a01925add7c0f99168a2c4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47842411856" target="_blank">2026-12-07 14:28:54</a></td></tr>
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

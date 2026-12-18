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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18634" onclick="CopyToClipboard('tag18634');return false;" class="tag-decoration">release</div><div id="tag3736" onclick="CopyToClipboard('tag3736');return false;" class="tag-decoration">release-8d603eb</div><div id="tag19476" onclick="CopyToClipboard('tag19476');return false;" class="tag-decoration">release-0.25.204</div><div id="tag14877" onclick="CopyToClipboard('tag14877');return false;" class="tag-decoration">release-v0</div><div id="tag15301" onclick="CopyToClipboard('tag15301');return false;" class="tag-decoration">release-v0.25</div><div id="tag8151" onclick="CopyToClipboard('tag8151');return false;" class="tag-decoration">release-v0.25.204</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/8d603eb65c7c1bbeaa46311576e8cda76cb9ab66" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50198270375" target="_blank">2026-12-18 01:06:16</a></td></tr>
<tr><td><div id="tag3271" onclick="CopyToClipboard('tag3271');return false;" class="tag-decoration">testing</div><div id="tag17143" onclick="CopyToClipboard('tag17143');return false;" class="tag-decoration">testing-b4281bb</div><div id="tag19339" onclick="CopyToClipboard('tag19339');return false;" class="tag-decoration">testing-0.25.212</div><div id="tag19244" onclick="CopyToClipboard('tag19244');return false;" class="tag-decoration">testing-v0</div><div id="tag9223" onclick="CopyToClipboard('tag9223');return false;" class="tag-decoration">testing-v0.25</div><div id="tag5985" onclick="CopyToClipboard('tag5985');return false;" class="tag-decoration">testing-v0.25.212</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/b4281bb5ae9f8e5a20b62bc544a10ed1d1b2778a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/50249190309" target="_blank">2026-12-18 07:34:07</a></td></tr>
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

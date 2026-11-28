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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag19999" onclick="CopyToClipboard('tag19999');return false;" class="tag-decoration">release</div><div id="tag30446" onclick="CopyToClipboard('tag30446');return false;" class="tag-decoration">release-667aa13</div><div id="tag7109" onclick="CopyToClipboard('tag7109');return false;" class="tag-decoration">release-0.25.56</div><div id="tag21060" onclick="CopyToClipboard('tag21060');return false;" class="tag-decoration">release-v0</div><div id="tag25788" onclick="CopyToClipboard('tag25788');return false;" class="tag-decoration">release-v0.25</div><div id="tag29479" onclick="CopyToClipboard('tag29479');return false;" class="tag-decoration">release-v0.25.56</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/667aa1351321a3ecd334b4f04cb565726b5e585a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/46156545451" target="_blank">2026-11-28 14:48:26</a></td></tr>
<tr><td><div id="tag14538" onclick="CopyToClipboard('tag14538');return false;" class="tag-decoration">testing</div><div id="tag6052" onclick="CopyToClipboard('tag6052');return false;" class="tag-decoration">testing-5cf3e66</div><div id="tag598" onclick="CopyToClipboard('tag598');return false;" class="tag-decoration">testing-0.25.56</div><div id="tag24551" onclick="CopyToClipboard('tag24551');return false;" class="tag-decoration">testing-v0</div><div id="tag18451" onclick="CopyToClipboard('tag18451');return false;" class="tag-decoration">testing-v0.25</div><div id="tag16669" onclick="CopyToClipboard('tag16669');return false;" class="tag-decoration">testing-v0.25.56</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/5cf3e667ec2da5b13b5f5673e9f5c7534cddd479" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/46156540906" target="_blank">2026-11-28 14:48:22</a></td></tr>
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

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12738" onclick="CopyToClipboard('tag12738');return false;" class="tag-decoration">release</div><div id="tag31566" onclick="CopyToClipboard('tag31566');return false;" class="tag-decoration">release-e68d094</div><div id="tag19610" onclick="CopyToClipboard('tag19610');return false;" class="tag-decoration">release-0.25.97</div><div id="tag19803" onclick="CopyToClipboard('tag19803');return false;" class="tag-decoration">release-v0</div><div id="tag3660" onclick="CopyToClipboard('tag3660');return false;" class="tag-decoration">release-v0.25</div><div id="tag11454" onclick="CopyToClipboard('tag11454');return false;" class="tag-decoration">release-v0.25.97</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/e68d09472cb354c96f543974010999a4646a3817" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47500183866" target="_blank">2026-12-05 08:38:54</a></td></tr>
<tr><td><div id="tag27260" onclick="CopyToClipboard('tag27260');return false;" class="tag-decoration">testing</div><div id="tag22760" onclick="CopyToClipboard('tag22760');return false;" class="tag-decoration">testing-49f5f46</div><div id="tag26020" onclick="CopyToClipboard('tag26020');return false;" class="tag-decoration">testing-0.25.97</div><div id="tag30786" onclick="CopyToClipboard('tag30786');return false;" class="tag-decoration">testing-v0</div><div id="tag21142" onclick="CopyToClipboard('tag21142');return false;" class="tag-decoration">testing-v0.25</div><div id="tag31213" onclick="CopyToClipboard('tag31213');return false;" class="tag-decoration">testing-v0.25.97</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/49f5f46cb6012d927a0c44db7b8a1e3f9601e6f3" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/47548936330" target="_blank">2026-12-05 17:37:34</a></td></tr>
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

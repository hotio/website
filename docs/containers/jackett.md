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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18169" onclick="CopyToClipboard('tag18169');return false;" class="tag-decoration">release</div><div id="tag4192" onclick="CopyToClipboard('tag4192');return false;" class="tag-decoration">release-5de8dc1</div><div id="tag1071" onclick="CopyToClipboard('tag1071');return false;" class="tag-decoration">release-0.25.164</div><div id="tag8482" onclick="CopyToClipboard('tag8482');return false;" class="tag-decoration">release-v0</div><div id="tag27920" onclick="CopyToClipboard('tag27920');return false;" class="tag-decoration">release-v0.25</div><div id="tag32307" onclick="CopyToClipboard('tag32307');return false;" class="tag-decoration">release-v0.25.164</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/5de8dc1f374d990d9559f90068649c8447f44a72" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49316668219" target="_blank">2026-12-14 15:03:34</a></td></tr>
<tr><td><div id="tag30687" onclick="CopyToClipboard('tag30687');return false;" class="tag-decoration">testing</div><div id="tag24579" onclick="CopyToClipboard('tag24579');return false;" class="tag-decoration">testing-97f6d1c</div><div id="tag13396" onclick="CopyToClipboard('tag13396');return false;" class="tag-decoration">testing-0.25.153</div><div id="tag12671" onclick="CopyToClipboard('tag12671');return false;" class="tag-decoration">testing-v0</div><div id="tag20110" onclick="CopyToClipboard('tag20110');return false;" class="tag-decoration">testing-v0.25</div><div id="tag22958" onclick="CopyToClipboard('tag22958');return false;" class="tag-decoration">testing-v0.25.153</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/97f6d1c33a7d806c35ba1e9a6541a092adf3da75" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49086352011" target="_blank">2026-12-13 08:18:35</a></td></tr>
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
